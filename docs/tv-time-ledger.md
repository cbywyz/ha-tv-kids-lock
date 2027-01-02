# 电视真实在线时长账本（Phase 1 双门槛探测 + Phase 2 电视端心跳直推，2027-01-02 凌晨）

> 适用：本机 HA（`/vol1/docker/homeassistant/config`，HA 2026.9.3 / Asia/Shanghai）。Phase 1 纯 HA 侧（5.4.9 即可）；Phase 2 需电视端 HaloTV **5.4.10（versionCode 457，本机已装）**直推桌面会话。完整实现细节与字段见 [`halo-tv-kids-ha` HA-INTEGRATION.md §10–§11](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。

## 为什么换

旧逻辑 `tv_watch_minutes_acc` 每分钟只要 `media_player.android_tv_192_168_8_103` 处于 `playing/paused/idle/on` 就给 `input_number.jin_ri_yi_guan_kan` +1；实测电视熄屏（`mWakefulness=Asleep`）后 HaloTV 的 8790 端口仍在监听、HA 媒体实体也常停在 `paused`，导致账面虚高（本机曾到 700+ 分钟），配额、零点重置、周报全跟着失准。

新口径：**HaloTV 桌面在前台且屏幕真的亮着** 的时间才算在线，按会话写入可审计账本 `llm_agent/tv_time_sessions.jsonl`，再把分钟同步回旧 `input_number` 保持面板与旧自动化兼容。5.4.10 起由电视端直接推 `start / 30s heartbeat / stop`，HA 以推送为准；probe 仅在老版本或无推送时兜底，推送新鲜时自动让位不双计。

## 双门槛探测（Phase 1，`llm_agent/tv_time.py probe`，15s）

1. `GET http://192.168.8.103:8790/d45w74hz/api/state`（2s 超时）能通 → HaloTV 桌面前台；`kids.active` / `kids.kind` → 模式 `kids/elders/normal`。**5.4.10 起**该接口多 `session` 字段（`active/sid/startAt/elapsed/mode/queued/updatedAt`）：有 `session` 时只有 `session.active == true` 才算在线；老版本无 `session` 保持原 reachability 语义。
2. `GET` HA REST `api/states/media_player.android_tv_192_168_8_103`（Bearer token 读自同目录 `.ha_token`，chmod 600，**不入库**），状态 ∈ `playing/paused/idle/on` 才算亮屏；`off/standby` 或读不到按不亮（保守）。

两条都满足才输出 `ON`。`end_reason`：`screen_off`（熄屏待机）、`screen_unknown`（屏幕态读不到）、`probe_off`（8790 不通）、`probe_gap`（>90s 无探测，按最后已知时刻关段）、`mode_change`、`host_reboot`、`stale_timeout`、`heartbeat_timeout`、`reboot`、`stop`、**`push_takeover`（改用心跳推送：探测中或被 push `start` 顶掉时截断关段）**。跨本地 00:00 自动拆段；计时用单调时钟 + boot_id 防时钟跳变；`flock` 互斥；原子写（tmp+fsync+`os.replace`）。

## 文件（NAS `/vol1/docker/homeassistant/config`）

| 文件 | 说明 |
|------|------|
| `llm_agent/tv_time.py` | 纯标准库账本脚本（50,927 B，SHA256 `a440f6f2492cf6c0e7d29caa534b718de6193bf813a2dddfb630f2192f583043`，755） |
| `llm_agent/tv_time_sessions.jsonl` | 一行一段：`id,sid,day,start_ms,end_ms,end_reason,mode,elapsed_s,total_s,source,part,closed_at`（`source=probe` / `push`） |
| `llm_agent/tv_time_state.json` | `active_probe / active_push / last_probe{ts_ms,online,foreground,screen,http,mode,error,push} / last_session` |
| `llm_agent/tv_time.lock` | `flock` 锁文件 |
| `llm_agent/.ha_token` | HA 长令牌（600，仅本机，绝不提交） |

CLI：`probe`（ON/OFF 给 binary_sensor）、`show`（一行 JSON 给两个 sensor）、`tick`（推送心跳超时）、`ingest <json|b64_json|->`（收 5.4.10 start/heartbeat/stop 事件）。环境变量：`TV_TIME_DIR / TV_TIME_URL / TV_TIME_TIMEOUT(2.0) / TV_TIME_HA_STATE_URL / TV_TIME_HA_TOKEN_FILE / TV_TIME_SCREEN_TIMEOUT(1.5) / TV_TIME_STALE_SEC(90) / TV_TIME_PUSH_TIMEOUT_SEC(90) / TV_TIME_NOW_MS / TV_TIME_MONO_MS / TV_TIME_BOOT_ID`。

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
- **`halotv_tv_time_session_ingest`（Phase 2 新增，alias「[电视] 桌面会话心跳入账」）**：webhook `halotv_tv_session_20270102_8c4f7a2e9b1d6a30`（POST，`local_only: false`）→ condition `trigger.json.sid is defined` → `shell_command.tv_time_ingest`（`payload = trigger.json | tojson | base64_encode`）→ `homeassistant.update_entity` 立即刷新 `binary_sensor.tv_desktop_online` / `sensor.tv_online_today` / `sensor.tv_last_session`；`mode: queued` / `max: 20`。实体 `automation.dian_shi_zhuo_mian_hui_hua_xin_tiao_ru_zhang`。

## 5.4.10 心跳直推（Phase 2，已上线）

- **电视端 `TvSessionReport.kt`**：`realStarted && !locked && vm.resumed && !vm.screenOff` 才开会话 `sid = s-<wallMs>-<8位hex>`；`start` 立即推，每 30s 推 `heartbeat`（`elapsed_s` 用 `SystemClock.elapsedRealtime()` 相对开始计算），离开/熄屏/切模式/销毁推 `stop`（`reason = pause / screen_off / stop / mode_change`）。直推 `POST http://192.168.3.222:8123/api/webhook/halotv_tv_session_20270102_8c4f7a2e9b1d6a30`（备用 `http://192.168.8.11:8123/...`），**不带 PIN / token**；事件先存 `SharedPreferences("tv_session_report").queue`（最多 120 条，新 heartbeat/stop 顶掉同 sid 旧 heartbeat），失败保留重试，`onAvailable` 恢复时 flush；离线只剩 `start`+`stop` 也能按 `start_ms + elapsed_s` 还原。`/api/state` 新增 `session` 字段供排查。
- **HA 侧防双计（`tv_time.py`）**：`http_probe` 看 `session.active`；`cmd_probe` 发现 `active_push` 新鲜（≤90s）就不开 probe 段，若遗留 `active_probe` 用 `trim_probe_for_push()` 截断到 `min(last_known_probe_end, push.start_ms)` 以 `push_takeover` 关段并清空，`last_probe.push=true`、输出 `ON`；`cmd_ingest` 收 `start` 同样先截断/清空 `active_probe`；`_collect_day()` 把 push 段当 cuts 从非 push 段扣除后再排序；`build_show()` 进行中会话 push 优先、与 probe 互斥。事件字段仍按 §Probe 协议：`sid,event,ts_ms,start_ms,elapsed_s,mode,reason,source`。
- **离线单测**（本机 `~/.workbuddy/tmp/halotv_ai/tvtime/test_tv_time.py`，stub `fcntl`）：原有用例 + 新增 3 组（`session.active` 三态；push 新鲜时 probe 不开段、stop 60s 落 `source=push`；push start 截断 probe 10s `push_takeover` + 25s = 35s、重叠记录防御去重 40s），`ALL TV_TIME TESTS PASSED`。

## 部署、备份、验收

- Phase 1 备份：`configuration.yaml.bak-tvtime-20270101-232406`、`automations.yaml.bak-tvtime-20270101-232406`、`automations.yaml.bak-tvk-sync-20270101-233659`。
- Phase 2 备份：`configuration.yaml.bak-tvtime2-20270101-235902`、`automations.yaml.bak-tvtime2-20270101-235902`、`llm_agent/tv_time.py.bak-tvtime2-20270101-235902`。
- 最终文件：`configuration.yaml` 82,838 B `b4f7753ba562f2c41d4f964cb5587512c4366c145c75331d0655465f6647aaa2`；`automations.yaml` 111,156 B `5d1250c2d18f51f31e1169b2eca53f74ed02281d349099f2d75699008fa7687d`；`tv_time.py` 50,927 B `a440f6f2492cf6c0e7d29caa534b718de6193bf813a2dddfb630f2192f583043`。
- `check_config` → `[]`；重启后 564 实体全部加载，新自动化 `on`；向 webhook POST 无效事件 `{"sid":"selftest-only","event":"ping"}` → HTTP 200、自动化 `last_triggered` 更新、error_log 出现预期的 `shell_command ... return code: 2`（证明 webhook → 自动化 → shell_command 链路通）。
- 电视：日本构建机 `:app:assembleStandardRelease`（`versionCode 457` / `5.4.10`，APK 7,376,667 B，SHA256 `e26eaa42bdf14803bd992d77dd8dd9068dd3275b9888c22dbb7501dde971cf06`，签名 `626bc0b3…` 不变）；`adb push /data/local/tmp/HaloTV5410.apk` + `pm install -r` 成功，`dumpsys package` 457 / 5.4.10；装前/装后 `/api/state` 快照 `tmp/halotv_ai/snap/pre5410_state.json` / `post5410_state.json`，`kids` 配置逐键一致仅 `usedMin` 8→10。
- Phase 1 实测：亮屏 23:32:48 开始会话，58.2s 时 `sensor.tv_online_today=1` 且 `input_number.jin_ri_yi_guan_kan=1`；熄屏 23:34:31 关段 `elapsed_s=103.5 / screen_off`，`sensor.tv_online_today=2`、最近会话「今天 23:32→23:34 · 2 分钟 · 熄屏」；恢复 Kids 后 23:35:17→23:36:02 记 `mode=kids` 45.5s，全天 `today_seconds=149.0 / sessions=2 / kids_min=1`；`input_number.ben_zhou_lei_ji_guan_kan` 1225→0；Kids 恢复 `active=true / quizSubject=16 / count=10 / passCount=8 / difficulty=0 / autoRead=true`，熄屏待机收尾。
- Phase 2 首次联调（端到端已通）：装 5.4.10 后拉起桌面即推 `start`，被切走时推 `stop(reason=pause)`，账本落两段 `source=push`：`s-1798819827155-191040e4`（kids 6.8s `pause`）与 `s-1798819862741-bc4bf23d`（kids 1.5s `pause`）；`sensor.tv_last_session` 显示「今天 00:10→00:10 · 0 分钟 · 桌面暂停」，`tv_online_today` 属性 `today_seconds=490.3 / sessions=3`，`tv_time_state.active_probe=null`（无 probe 段双计），电视 `/api/state.session` 返回 `active:false, queued:0` 与账本一致。
- Phase 2 三项补测（2027-01-02 00:44–00:50，全部通过）：
  - **① 连续亮屏 + 30s 心跳**：置前桌面后会话 `s-1798821893184-e5c28911`（normal）持续 99.4s，电视 `session.elapsed` 随心跳 `2 → 32 → 62.2`、`queued=0`；HA `active_push.last_elapsed_s` `0.0 → 30.001（last_seen_ms=1798821931383）→ 60.001（1798821961603）`；全程 `active_probe=null`、`last_probe.push=true / online=true`，probe 未开段，不双计。
  - **② 熄屏 `stop(screen_off)`**：`input keyevent 223` → 账本 `s-1798821893184-e5c28911:0` `elapsed_s=99.4 / end_reason=screen_off / mode=normal / source=push / closed_at 00:46:41`，`active_push=null`，`last_session` 显示 `seconds=99.4, reason=screen_off`（00:44→00:46），`binary_sensor.tv_desktop_online` 00:46:44 置 off。误触亮屏另落 `s-1798821995539-aa8f01e3` 0.4s `screen_off`。
  - **③ 断网排队 + 恢复补发**：`s-1798821996391-d850f3ab` 首个 30.001s 心跳送达后 `settings put global http_proxy 127.0.0.1:9` 断网；电视 `elapsed=60 / queued=1` 时 HA 仍停在 `last_elapsed_s=30.001`（未入账）；删除代理（`settings get` → `null`）并 `input keyevent 3` 触发 `onPause` 后队列 flush，同 sid 旧 heartbeat 被 stop 顶掉，`queued=0`，落 `s-1798821996391-d850f3ab:0` `elapsed_s=69.5 / end_reason=pause / source=push`（`start_ms+elapsed_s` 还原整段），并自动新开 `s-1798822070927-2b1f4db3`。
  - **汇总**：`tv_online_today` 属性 `today_seconds 831.7 → 1001.0`（+169.3s = 99.4 + 0.4 + 69.5）、`sessions 5 → 8`（state 14→17，online=true）；恢复 Kids 后 `mode_change` 段 `s-1798822070927-2b1f4db3:0` 105.7s `source=push`，新 kids 会话 `s-1798822176614-b535e861` 熄屏落 27.4s `screen_off`；最终 `state=19 / today_seconds=1134.1 / sessions=10 / online=false`，`tv_last_session=今天 00:49→00:50 · 0 分钟 · 熄屏`，电视恢复 Kids（`active=true / kind=kids / lock="" / quizSubject=16 / count=10 / passCount=8 / difficulty=0 / autoRead=true`）并熄屏待机，`http_proxy=null`，adb 已断开，`input_boolean.dian_shi_pin_dao_suo_ding=off`。

### ⚠ 断网测试的收尾坑（2027-01-02 11:15 修复，用户 152/153）

- ③ 里 `settings put global http_proxy 127.0.0.1:9` 之后只 `settings delete global http_proxy` **不够**：Android 8.1 实际把代理存到 `global_http_proxy_host=127.0.0.1` / `global_http_proxy_port=9`，`http_proxy` 键本身删 0 行，host/port 还在，重启电视也不清；而且只删键不会通知 `ConnectivityService` 刷新内存代理。
- 后果：云视听小电视等走系统代理的 App 全部连 `127.0.0.1:9` 报 `ECONNREFUSED`（logcat `NetworkErrorReport: Failed to connect to /127.0.0.1:9`），看起来像「电视没网」；HaloTV 不走系统代理，ping / 天气 / `/api/ai/test` 都正常，容易误判成 ADB 掉线。
- 正确收尾：`settings delete global global_http_proxy_host`、`global_http_proxy_port`、`global_http_proxy_exclusion_list`、`global_proxy_pac_url`、`http_proxy` → `settings put global http_proxy :0`（关键，触发刷新）→ 再 delete `http_proxy`/host/port → `settings list global | grep -i proxy` 确认只剩空值键；验证 `logcat -c` 后重开目标 App 无 `127.0.0.1:9` 日志。**以后断网测试尽量别再动系统代理**。
- 详细记录见 `halo-tv-kids-ha/HA-INTEGRATION.md` §11.5。

## 后续（Phase 2 之后）

周报改成直接读账本并加日报/周均；飞书可问「今天看了多久 / 最近一次什么时候」；长时间空闲与超配额提醒；面板补「真实在线 / 最近会话」卡片。
