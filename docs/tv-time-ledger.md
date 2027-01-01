# 电视真实在线时长账本（Phase 1，2027-01-02 凌晨）

> 适用：本机 HA（`/vol1/docker/homeassistant/config`，HA 2026.9.3 / Asia/Shanghai）。不改电视 APK（5.4.9 / 456 即可），纯 HA 侧。完整实现细节与字段见 [`halo-tv-kids-ha` HA-INTEGRATION.md §10](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。

## 为什么换

旧逻辑 `tv_watch_minutes_acc` 每分钟只要 `media_player.android_tv_192_168_8_103` 处于 `playing/paused/idle/on` 就给 `input_number.jin_ri_yi_guan_kan` +1；实测电视熄屏（`mWakefulness=Asleep`）后 HaloTV 的 8790 端口仍在监听、HA 媒体实体也常停在 `paused`，导致账面虚高（本机曾到 700+ 分钟），配额、零点重置、周报全跟着失准。

新口径：**HaloTV 桌面在前台且屏幕真的亮着** 的时间才算在线，按会话写入可审计账本 `llm_agent/tv_time_sessions.jsonl`，再把分钟同步回旧 `input_number` 保持面板与旧自动化兼容。

## 双门槛探测（`llm_agent/tv_time.py probe`，15s）

1. `GET http://192.168.8.103:8790/d45w74hz/api/state`（2s 超时）能通 → HaloTV 桌面前台；`kids.active` / `kids.kind` → 模式 `kids/elders/normal`。
2. `GET` HA REST `api/states/media_player.android_tv_192_168_8_103`（Bearer token 读自同目录 `.ha_token`，chmod 600，**不入库**），状态 ∈ `playing/paused/idle/on` 才算亮屏；`off/standby` 或读不到按不亮（保守）。

两条都满足才输出 `ON`。`end_reason`：`screen_off`（熄屏待机）、`screen_unknown`（屏幕态读不到）、`probe_off`（8790 不通）、`probe_gap`（>90s 无探测，按最后已知时刻关段）、`mode_change`、`host_reboot`、`stale_timeout`、`heartbeat_timeout`、`reboot`、`stop`。跨本地 00:00 自动拆段；计时用单调时钟 + boot_id 防时钟跳变；`flock` 互斥；原子写（tmp+fsync+`os.replace`）。

## 文件（NAS `/vol1/docker/homeassistant/config`）

| 文件 | 说明 |
|------|------|
| `llm_agent/tv_time.py` | 纯标准库账本脚本（45,512 B，SHA256 `5c914cf7…`，755） |
| `llm_agent/tv_time_sessions.jsonl` | 一行一段：`id,sid,day,start_ms,end_ms,end_reason,mode,elapsed_s,total_s,source,part,closed_at` |
| `llm_agent/tv_time_state.json` | `active_probe/active_push/last_probe{ts_ms,online,foreground,screen,http,mode,error}/last_session` |
| `llm_agent/tv_time.lock` | `flock` 锁文件 |
| `llm_agent/.ha_token` | HA 长令牌（600，仅本机，绝不提交） |

CLI：`probe`（ON/OFF 给 binary_sensor）、`show`（一行 JSON 给两个 sensor）、`tick`（心跳超时，5.4.10 预留）、`ingest <json|b64_json|->`（收 5.4.10 start/heartbeat/stop 事件）。环境变量：`TV_TIME_DIR / TV_TIME_URL / TV_TIME_TIMEOUT(2.0) / TV_TIME_HA_STATE_URL / TV_TIME_HA_TOKEN_FILE / TV_TIME_SCREEN_TIMEOUT(1.5) / TV_TIME_STALE_SEC(90) / TV_TIME_PUSH_TIMEOUT_SEC(90) / TV_TIME_NOW_MS / TV_TIME_MONO_MS / TV_TIME_BOOT_ID`。

## 新实体（`configuration.yaml` command_line + customize）

| 实体 | 轮询 | 含义 |
|------|------|------|
| `binary_sensor.tv_desktop_online` | 15s / timeout 8 | 电视桌面·在线（ON/OFF） |
| `sensor.tv_online_today` | 30s / timeout 5 | 电视桌面·今日在线分钟（`min`，`state_class: measurement`）；属性 `online,today_minutes,today_seconds,yesterday_minutes,first_on,last_off,sessions,longest_min,kids_min,headline,active,stamp` |
| `sensor.tv_last_session` | 30s / timeout 5 | 电视桌面·最近会话文本（如 `今天 23:32→23:34 · 2 分钟 · 熄屏` / `进行中 · 23:32 起 · 不足 1 分钟 · 儿童模式`）；属性 `online,last_session_text,last_session,active,stamp` |

旧 Lovelace 面板（`lovelace.xiaomi_tv`、`lovelace.tv-remote`）仍读 `input_number.jin_ri_yi_guan_kan` / `mei_ri_guan_kan_pei_e`，不用改：同步自动化喂真实分钟。

## 自动化改造（`automations.yaml`）

- `tv_watch_minutes_acc`：不再 `time_pattern /1` 给旧计数器 +1；trigger `sensor.tv_online_today`（忽略 unknown/unavailable/none/''），action `input_number.set_value jin_ri_yi_guan_kan = 账本今日分钟`。
- `tv_quota_enforce`：trigger 改 `sensor.tv_online_today` + `input_number.mei_ri_guan_kan_pei_e`；条件 `used = sensor.tv_online_today`，`quota>0 and used>=quota`、非今晚自由、`jin_ri_pei_e_yi_yong_jin off`；超额上锁/飞书文案用真实分钟。
- `tv_daily_reset`：改 00:01:30 触发；`ben_zhou_lei_ji_guan_kan += state_attr('sensor.tv_online_today','yesterday_minutes')`；`jin_ri_yi_guan_kan = sensor.tv_online_today`（账本今日）；其余复位不变。
- `tv_weekly_report`：原样保留（它读的旧计数器现由账本喂真）。
- `tv_halotv_kids_sync`（顺带修）：去掉 `media_player unavailable/unknown→playing/paused/idle/on` 和 `homeassistant start` 两条触发，只保留 `input_boolean.dian_shi_pin_dao_suo_ding` 状态变化（与 description 一致），`condition: []`，action 不变。否则 HA 重启 / 唤醒电视 / 本机 adb 占线恢复都会把儿童模式误退（`halotv_kids_leave`）。

## 部署、备份、验收

- 备份：`configuration.yaml.bak-tvtime-20270101-232406`、`automations.yaml.bak-tvtime-20270101-232406`、`automations.yaml.bak-tvk-sync-20270101-233659`。
- 最终文件：`configuration.yaml` 82,628 B `8fd4ff473e71c9288105205ba57cb0b63be1fcd5e727adec6b392c4b04b16e1c`；`automations.yaml` 110,341 B `1916db1369c6c5ff803a245f574a7b479eca06ea56a577d0adbad072d72cad3b`；`tv_time.py` `5c914cf7542f48b67b45af74014b843a90b1d3032adf2875a7ae8bb73d3d72f5`。
- `check_config` → `[]`；重启后 563 实体全部加载，`/api/error_log` 无相关报错。
- 实测：亮屏 23:32:48 开始会话，58.2s 时 `sensor.tv_online_today=1` 且 `input_number.jin_ri_yi_guan_kan=1`；熄屏 23:34:31 关段 `elapsed_s=103.5 / screen_off`，`sensor.tv_online_today=2`、最近会话「今天 23:32→23:34 · 2 分钟 · 熄屏」；恢复 Kids 后 23:35:17→23:36:02 记 `mode=kids` 45.5s，全天 `today_seconds=149.0 / sessions=2 / kids_min=1`；`input_number.ben_zhou_lei_ji_guan_kan` 1225→0；Kids 恢复 `active=true / quizSubject=16 / count=10 / passCount=8 / difficulty=0 / autoRead=true`，熄屏待机收尾。
- 离线单测（本机 `~/.workbuddy/tmp/halotv_ai/tvtime/test_tv_time.py`，stub `fcntl`）：探测/亮屏门槛/模式拆段/probe_gap/跨日拆段/push 幂等与超时/离线 stop 重建全过。

## 5.4.10 预留协议（`ingest`）

事件字段：`sid|sessionId`、`event|type`=start/heartbeat/stop、`ts_ms`、`start_ms|startAt`、`elapsed_s|elapsedSec`、`mode|kind`、`idle_s|idleSec`、`reason`；支持原始 JSON、base64 JSON 或 stdin。同一 sid 幂等；新 sid start 把旧未关会话按 `reboot` 关掉；stop 用 `start_ms+elapsed_s` 定结束；>90s 无心跳按 `heartbeat_timeout` 关段；已关闭 sid 返回 `ignored: already_closed`；离线只补 stop 带 `start_ms+elapsed_s` 也能重建。

建议 5.4.10 电视端：进入桌面/切前台 `start`、每 30s `heartbeat`（带累计 `elapsed_s`、`mode`、`idle_s`）、离开/熄屏 `stop`；webhook 用独立随机 ID URL（不带 PIN）直连 `http://192.168.3.222:8123`，断网本地排队恢复补发；`/api/state` 增 `session` 字段。HA 侧后续可把周报改成直接读账本、飞书查时长、空闲/超额提醒，以及面板加真实在线卡片。
