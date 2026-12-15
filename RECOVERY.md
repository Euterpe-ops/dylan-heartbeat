# Dylan Heartbeat 恢复与排错

本 fork 的自动推送运行在 Supabase。换 ChatGPT 账号后，打开这个仓库，用原来的 Supabase 账号登录[控制台](https://supabase.com/dashboard/projects)即可接手。GitHub 保存实现与配置样例，线上开关、历史数据和密钥由各服务保管。

**交接基线（2026-12-15）**　代码 [`98be916`](https://github.com/Euterpe-ops/dylan-heartbeat/commit/98be916)，Edge Function `heartbeat` v7，JWT 验证开启。当时通过 Cron 暂停，函数仍为 `ACTIVE`，设置表里 `enabled = true`。接手时先查实时状态。

可以直接把下面这段交给新对话。

> 请阅读 https://github.com/Euterpe-ops/dylan-heartbeat/blob/codex/heartbeat-recovery/RECOVERY.md ，接手 Supabase 上的 heartbeat。手册在 `codex/heartbeat-recovery` 分支，请对照当前生产版本核实代码。先只读核对原项目、Cron、设置、手机上报、模型调用和 Bark 结果。只报告状态、时间和统计，隐藏密钥与消息正文。只在我明确要求恢复时启用已有任务，并核实下一轮执行结果。

## 找到原项目

在 Dashboard 找同时包含 **Edge Functions → heartbeat** 和 **Table Editor → dylan_heartbeat_runs、dylan_heartbeat_settings、phone_activity** 的项目。项目 URL 中的项目编号可用于 CLI 的 `--project-ref`。若有多个候选，核对手机上报目标所在的项目和最后运行时间。项目本身若处于 Paused，先在 Dashboard 恢复项目，再查 Cron。

在该项目的 SQL Editor 运行下面的只读查询。旧任务名中的 `30` 是历史名称，实际频率由 `schedule` 决定。新部署示例使用 `10`，两者指向同一个函数时只保留一个调度入口启用。

```sql
select jobid, jobname, active, schedule,
       command like '%/functions/v1/heartbeat%' as targets_heartbeat
from cron.job
where jobname like 'dylan-heartbeat-%' or command like '%/functions/v1/heartbeat%';

select enabled, chat_app_name, attention_window_start_minute, attention_window_end_minute,
       attention_wake_after_minutes, off_hours_wake_after_minutes,
       attention_check_interval_minutes, off_hours_check_interval_minutes,
       min_push_gap_minutes, max_tokens, wake_if_no_activity, weather_enabled
from public.dylan_heartbeat_settings where id = true;

select max(opened_at) at time zone 'Asia/Shanghai' as last_report_bj,
       max(opened_at) filter (where lower(app_name) = 'kelivo')
         at time zone 'Asia/Shanghai' as last_named_kelivo_bj
from public.phone_activity;
```

原配置为北京时间 19:00–次日 02:00，Kelivo 离开满 45 分钟后，模型判断间隔至少 30 分钟。其他时段对应 240 和 120 分钟。Cron 每 10 分钟检查，`min_push_gap_minutes = 0`，`max_tokens = 256`，无活动兜底和天气均关闭。实际以设置表为准。

## 恢复或暂停原任务

1. 核对目标任务、函数和表。确认旧 Railway 或本地 `wake_up.js` 没有同时运行。若手机上报过期，先打开并关闭一次 Kelivo，按下文核对事件。陈旧的结束时间也可能达到唤醒门槛。
2. 原项目的 Vault 应有 `dylan_project_url`、`dylan_anon_key`、`dylan_heartbeat_secret`。Edge Function 所需名称见[配置模板](supabase/functions/.env.example)。只核对名称，沿用现有值。若设置表的 `enabled` 为假，先查清停用原因，恢复业务时还需将其打开。
3. **要求恢复时**，在 Dashboard → Cron 启用查到的那一行，或者单独执行下方恢复语句。此后可能产生模型费用和手机推送。仅排查问题时跳到下一节。

```sql
-- 恢复原项目。只在匹配到唯一的目标任务且当前已暂停时执行。
with jobs as (
  select jobid, jobname, active, command like '%/functions/v1/heartbeat%' as target
  from cron.job
  where jobname like 'dylan-heartbeat-%' or command like '%/functions/v1/heartbeat%'
)
select jobid, cron.alter_job(jobid, active := true)
from jobs
where jobname = 'dylan-heartbeat-every-30-minutes' and target and not active
  and (select count(*) from jobs) = 1;
```

返回零行时复查当前状态和名称。若任务已存在，跳过迁移、部署和 `cron.example.sql`。若只有任务缺失，核对 Vault 后仅从[示例](supabase/cron.example.sql)提取 `select cron.schedule(...)`，按实际名称维护。

**再次暂停**时关闭同一行的开关，或单独执行下面的 SQL。已在途的请求可能继续完成。

```sql
select jobid, cron.alter_job(jobid, active := false)
from cron.job
where jobname = 'dylan-heartbeat-every-30-minutes'
  and command like '%/functions/v1/heartbeat%' and active;
```

切换后重查 `active`。恢复后等到下一个整十分钟，再给函数一两分钟完成。出现新记录（含 `skipped`）即可确认调度到达。暂停后核对在途请求已结束，下一时间段应无新增运行。

## 查推送和费用

以下查询只展示时间、状态和统计。时间统一为北京时间。

```sql
select started_at at time zone 'Asia/Shanghai' as started_bj,
       finished_at at time zone 'Asia/Shanghai' as finished_bj, status,
       case when status = 'skipped' then reason
            when status = 'error' and reason like 'Bark%' then 'Bark'
            when status = 'error' and reason like '模型%' then 'model'
            when status = 'error' and reason like 'Supabase%' then 'database'
       end as stage_or_skip_reason,
       model_decided_at at time zone 'Asia/Shanghai' as model_bj,
       prompt_tokens, completion_tokens
from public.dylan_heartbeat_runs order by started_at desc limit 24;

select count(*) as checks, count(model_decided_at) as model_returns,
       count(*) filter (where status = 'pushed') as pushed,
       count(*) filter (where status = 'no_action') as silent,
       count(*) filter (where status in ('error','push_failed')) as errors,
       coalesce(sum(prompt_tokens + completion_tokens), 0) as recorded_tokens,
       max(model_decided_at) at time zone 'Asia/Shanghai' as last_model_bj,
       max(finished_at) filter (where status = 'pushed')
         at time zone 'Asia/Shanghai' as last_push_bj
from public.dylan_heartbeat_runs where started_at >= now() - interval '7 days';
```

| 现象 | 下一步 |
| --- | --- |
| 没有新记录 | 先查项目及 Cron 开关。再查 `cron.job_run_details` 的 `status` 和 Edge Functions → heartbeat → Invocations。Cron 成功只表示请求已排队。401 时核对 Vault 里的项目 URL、用于 Bearer 的 anon JWT 和与函数一致的 `HEARTBEAT_SECRET`。 |
| `skipped` | 该轮在模型请求前结束。`disabled` 查设置，`kelivo_currently_active`、`no_kelivo_end_data`、`kelivo_recently_ended` 查上报和门槛，`model_cooldown`、`push_cooldown` 查上次时间。 |
| `no_action` | 模型已返回。可能选择静默、仅写日记或输出为空，仍可能收费。 |
| `pushed` 但手机没收到 | 函数判定 Bark 接口成功。用 `finished_bj` 对照 Bark 消息列表，核对当前设备 Key、Bark 服务器、iOS 通知和专注模式。服务端记录无法证明手机已展示。 |
| `error` 或长时间 `running` | 在控制台私下查看对应时间的函数日志。查模型额度、超时、Bark 响应和数据库回写。`model_decided_at` 有值说明模型已返回。Bark 失败可能留下零 Token，模型超时也可能已计费。 |

准确金额按供应商账单核对。历史部署使用 [OpenRouter Activity](https://openrouter.ai/activity)，按实际密钥、模型和时间筛选。直接 POST 到函数会进入真实调用流程，排障优先用上述查询。

## 手机活动与重建

仅当原项目无法恢复时，才需要重建。GitHub 含函数、默认提示词、迁移和调度模板。另需准备模型服务地址、模型 ID、API Key、当前 Bark 设备 Key、手机上报自动化，以及需要保留的数据库备份。密钥放入私密配置，GitHub 只存占位符。

1. **手机上报**由仓库外的手机自动化负责。新库缺少 `phone_activity` 时，优先从原库恢复表和上报配置。下方给出可供函数读取的最小表结构。写入端需通过受控的服务端或有相应 INSERT 权限的认证用户接入，手机端只持有上报所需的权限。

   ```sql
   create table public.phone_activity (
     id bigint generated by default as identity primary key,
     app_name text not null,
     action text not null check (action in ('open','close')),
     opened_at timestamptz not null default now()
   );
   alter table public.phone_activity enable row level security;
   ```

2. **验收手机事件**。打开 Kelivo 写入 `{"app_name":"Kelivo","action":"open"}`，退出时写入 `{"app_name":"Kelivo","action":"close"}`。旧自动化退出时也可写 `EMPTY`，函数按前一次打开的应用配对。两次均用各自发生时间，跨时区传带偏移的时间戳。查询最近一次开关前后的事件，确认顺序正确。

   ```sql
   select opened_at at time zone 'Asia/Shanghai' as event_bj, action,
          case when lower(app_name) = 'kelivo' then 'Kelivo'
               when upper(app_name) = 'EMPTY' then 'EMPTY' else 'other' end as app
   from public.phone_activity order by opened_at desc limit 10;
   ```

3. **部署**。按 [SUPABASE_EDGE.md](SUPABASE_EDGE.md) 顺序执行两个迁移、设置函数 Secrets、部署函数，最后配置 Vault 和 Cron。新项目生成新的随机共享值，分别填写到 `HEARTBEAT_SECRET` 和 `dylan_heartbeat_secret`。核对 CLI 所链接的项目，示例中的三个占位符在私密环境替换。创建 Cron 即开始调度。

## 维护入口

- [函数入口](supabase/functions/heartbeat/index.ts) 的 `handleHeartbeat` 串起时间段去重、设置、Kelivo 状态、冷却、模型、Bark 和日志。查上报配对看 `fetchPhoneActivity` 和 `getChatActivityState`，查输出看 `callModel`、`parsePushText`、`sendBark`。
- [默认提示词](supabase/functions/heartbeat/prompt.ts) 可被 `WAKE_PROMPT_TEMPLATE` 覆盖。最近 20 条判断用于冷却，仅本次 Kelivo 结束后的判断进入模型上下文。历史问题与取舍见[迁移备忘](MIGRATION_RAILWAY_TO_SUPABASE.md)。
- 修改函数后，在仓库根目录用 `supabase functions deploy heartbeat --project-ref <项目编号>` 部署并核对版本。GitHub 提交和函数部署是两个步骤。`npm test` 覆盖旧版 Node 工具，Edge 链路按上文检查实际运行记录。
