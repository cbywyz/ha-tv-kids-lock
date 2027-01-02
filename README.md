# 电视「家长管控」教程：音量上限锁 + 信号源锁 + 儿童观看定时锁 + 每日配额 / 分时段模式 / 倒计时暂停（Home Assistant）

> 不改电视系统、不装电视端 App，管控放在电视**外面**——孩子拿遥控器无解。
>
> 方案与品牌无关：小米、索尼、TCL、Apple TV、各类电视盒子……只要电视能接入 Home Assistant，这套教程就能直接套用。**本文以小米电视为例**，其它品牌只是接入方式不同（见「三、准备工作」对照表），自动化部分完全通用。
>
> 电视端装了 HaloTV 5.3 桌面的，还能把桌面儿童模式 + 趣味答题接进 HA：推荐用改包版 [`halo-tv-kids-ha`](https://github.com/cbywyz/halo-tv-kids-ha)，HA 一条命令秒弹题并指定题型 / 难度 / 题量，答错留在本题重选且错题重答不计分，朗读默认手动可切自动，答完或退出答题自动解除频道锁；**5.4.6 起还内置「AI 接入」（扫码把 HA 飞书智能体的网关 / Key / 模型配进电视，凭证不内置 APK）与答题成长报告 / 自适应调参，5.4.7 起新增「AI 智能出题」（HA 调大模型现场出题推到电视，独立粉色面板，题型 16），5.4.8 起答题页标题随本轮题型变化（综合「趣味答题」/ 具体题型显示题型名 / AI「智能出题」）；2027-01-02 起 AI 智能出题带自适应难度档位 L1–L5（连续答对升档、正确率 <80% 降档，纯 HA 侧），并支持**手动锁定档位**（面板下拉 + 应用难度 / 降一档 / 恢复自动，飞书也能说）与**自定义题目要求**（≤80 字，优先于 16 主题下拉）**；5.4.9 起保留答题页「家长」按钮但堵死电视端退出 / 加时（输对 PIN 只提示用家长手机操作），控制中心同步去掉退出入口，设置新增「修改密码」+ 接口 `POST /api/kids/pin`（本机 PIN 已轮换并同步 HA）；5.4.10 起电视桌面会话 `start / 30s heartbeat / stop` 经独立 webhook 直推 HA（`/api/state` 增 `session`，断网本地排队补发，HA 以推送为准、probe 让位不双计）**，见 [5.5 节](#55-联动电视端-halotv-53-桌面可选自带题库--答题)、[docs/halotv-54-ai-quiz-growth.md](docs/halotv-54-ai-quiz-growth.md) 与 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md)。原版 5.3 零改包方案也保留。
>
> **2027-01-02 起，斐讯 T1 盒子（HaloTV 6.0.2）也接上了同一套**：`tv-remote` 仪表盘 **T1 盒子** 视图底部新增独立的「HaloTV T1 儿童答题」面板（内置题库出题 + AI 智能出题 + 档位锁定），实体、脚本、状态目录 `llm_agent/t1/` 与小米电视完全隔离、互不影响，见 [docs/t1-remote-quiz.md](docs/t1-remote-quiz.md)。

本仓库六个文件：

| 文件 | 作用 |
|------|------|
| `README.md` | 教程正文（你正在看） |
| `tv_lock_automations.yaml` | 23 条自动化合集，可直接粘贴 |
| `helpers-example.yaml` | 辅助元素（helper）定义 |
| `scripts-example.yaml` | 5 个家长一键情景脚本 |
| `halotv-53-example.yaml` | 可选：电视端 HaloTV 5.3 桌面联动（原版零改包示例；改包版见 5.5 节路线 A） |
| `halotv-54-example.yaml` | 可选：HaloTV 5.4.8 / 5.4.9 / 5.4.10 增补——`sensor.halotv_ai_access` / `sensor.halotv_ai_quiz` / `sensor.halotv_quiz_growth` / `input_select.halotv_ai_topic|count` / `shell_command.halotv_ai_quiz_*` / `halotv_ai_pair` 示例（`scripts.yaml` 的 AI 出题脚本全文见文件末尾注释） |

基础篇（音量锁 / 信号源锁 / 定时锁）看第三～五章；进阶玩法（每日配额 / 分时段 / 续杯 / 周报）看 [docs/advanced.md](docs/advanced.md)。电视装了 HaloTV 5.3 桌面、想让 HA 直接用它的儿童模式和题库，看 [5.5 节](#55-联动电视端-halotv-53-桌面可选自带题库--答题)：**改包版 `halo-tv-kids-ha`（推荐，HA 直接秒弹题）** 与 **原版零改包方案**（详见 [docs/halotv-53-integration.md](docs/halotv-53-integration.md)）。**只想快速上手，只做基础篇就够。**

## 相关仓库（同一系列教程）

- [halo-tv-kids-ha](https://github.com/cbywyz/halo-tv-kids-ha) —— HaloTV 儿童答题 × Home Assistant 改包版：随时秒弹题、指定题型 / 难度 / 题量 / 过关数，内置数一数 / 看图识物 / 猜谜语 + 家长大班题库；答错留题重答不计分、朗读默认手动可切自动、答题结束自动解除频道锁；**5.4.6 电视端「AI 接入」扫码配对（凭证不内置）+ HA 自动配对 / 答题成长报告 + 自适应调参；5.4.7 新增「AI 智能出题」（题型 16，`ai_quiz.py` 调大模型现场出题，独立 AI 题库与粉色面板）；5.4.8 答题页标题随题型变（数一数 / 识图 / 数学 …，AI = 智能出题，综合 = 趣味答题）；AI 智能出题自适应难度 L1–L5（纯 HA 侧）；5.4.9 电视端堵死退出儿童模式 / 加时 + 修改家长密码 `POST /api/kids/pin`；5.4.10 桌面会话心跳直推 HA（Phase 2，`/api/state.session`，独立 webhook 不带 PIN，断网补发）**（`kids-v5.4.10`）
- [ha-qqmusic-checkin](https://github.com/cbywyz/ha-qqmusic-checkin) —— QQ音乐超级会员福利站每日签到：纯标准库脚本 + HA 一键部署 + 总览子视图 + 凭证状态卡
- [phicomm-t1-android-tv](https://github.com/cbywyz/phicomm-t1-android-tv) —— 斐讯 T1 盒子接入 HA：adb 遥控面板 / 折叠数字键盘 / **中文输入** / 开机优化（同一套 HA 底座，接进来直接套本仓库管控）
- [ha-midea-hualing-ac](https://github.com/cbywyz/ha-midea-hualing-ac) —— 美的/华凌空调接入 HA
- [ha-hualing-fan-broadlink](https://github.com/cbywyz/ha-hualing-fan-broadlink) —— 华凌风扇红外遥控接入 HA
- [gree-yapqf-broadlink-smartir](https://github.com/cbywyz/gree-yapqf-broadlink-smartir) —— 格力空调 Broadlink+SmartIR 接入 HA
- [phicomm-aircat-m1](https://github.com/cbywyz/phicomm-aircat-m1) —— 斐讯悟空 M1 空气检测仪复活记
- [jdcloud-nezha-ax3000-rescue](https://github.com/cbywyz/jdcloud-nezha-ax3000-rescue) —— 京东云哪吒 AX3000 刷机变砖与救砖实录

---

## 目录

- [一、为什么做这个](#一为什么做这个)
- [二、方案架构](#二方案架构)
- [三、准备工作](#三准备工作)
- [四、第一步：创建辅助元素](#四第一步创建辅助元素)
- [五、第二步：基础三道锁](#五第二步基础三道锁)
  - [5.1 音量上限锁](#51-音量上限锁) · [5.2 信号源锁定](#52-信号源锁定) · [5.3 儿童观看定时锁](#53-儿童观看定时锁) · [5.4 倒计时可暂停](#54-倒计时可暂停) · [5.5 联动 HaloTV 5.3 桌面](#55-联动电视端-halotv-53-桌面可选自带题库--答题)
- [六、进阶玩法（概览）](#六进阶玩法概览)
- [七、面板卡片建议](#七面板卡片建议)
- [八、详细文档](#八详细文档避坑--电视本体折腾)
- [九、更新日志](#九更新日志)

---

## 一、为什么做这个

几乎所有品牌的「家长管控」只有一个电视端「儿童模式」：设密码、圈内容。但这有个绕不开的难点——**密码长在电视上，孩子盯着看两遍就记住了**；而且没有「锁信号源 / 限时长 / 限音量」这种精细开关。

思路反过来：**把管控从电视里搬到电视外**。电视接入 HA 后就是一个 `media_player` 实体，音量、信号源、开关机都能远程读写，于是能做到电视端做不到的粒度：

- **音量上限锁**：可随意调小，超过上限自动拉回；
- **信号源锁**：锁定某输入（如机顶盒 HDMI 1），被切走秒切回；
- **儿童定时锁**：设定观看时长，到点自动上锁；再设锁定时长，到点自动解锁（或一直锁到家长手动解）。

孩子在电视前无论按什么，都拗不过电视背后的自动化——**没有密码可破，因为根本就没有密码**。

## 二、方案架构

```
┌──────────────┐  集成通道(云/局域网) ┌─────────────────┐
│  电视(被管)   │ ◄─────────────────► │  Home Assistant  │
│              │    media_player     │  (管控大脑)       │
└──────────────┘                     └───────┬─────────┘
                                          │ 自动化
                            ┌─────────────┼─────────────┐
                            ▼             ▼             ▼
                        音量上限锁      信号源锁      儿童定时锁
```

| 管控 | 手段 | 关键点 |
|------|------|--------|
| 音量上限 | 监听 `volume_level`，超限立即拉回 | 0.5% 死区防自触发 |
| 信号源 | 锁定即**无条件强切** + ADB 10s 校验兜底 | 不信任电视上报的 `source`（会停更） |
| 定时锁 | HA 原生 `timer` 倒计时到点开锁 | 手动锁永不自动解除 |

> 可选增强：若电视端装了 HaloTV 5.3 桌面，可把 HA 总开关同步进桌面儿童模式与自建题库（见 [5.5 节](#55-联动电视端-halotv-53-桌面可选自带题库--答题)）：推荐用改包版 [`halo-tv-kids-ha`](https://github.com/cbywyz/halo-tv-kids-ha)，HA 可直接 `POST /api/kids/ha/quiz` 秒弹题；原版 5.3 可用零改包接口同步。此时 HA 管策略与强切，桌面管白名单、计时与答题体验。

## 三、准备工作

1. **Home Assistant**：任意部署方式均可（我跑在软路由 Docker 里）。
2. **电视接入 HA**（各品牌对照）：

   | 设备类型 | 接入方式 |
   |----------|----------|
   | 小米电视（示例） | Xiaomi Miot 集成（走米家云，偶发丢指令需补发） |
   | 索尼 / TCL / 雷鸟等 Android TV、安卓盒子 | HA 内置 **Android TV** 集成（局域网直连，秒达） |
   | Apple TV | `apple_tv` 集成 |
   | Fire TV | ADB 方式 |
   | 部分 LG / 三星 | webOS / 各自集成（先看 `source_list`） |

   接入后确认实体有 `volume_level` 和 `source` 能力即可整套部署。**小米电视建议加接 Android TV 集成做 ADB 辅助通道**——音量双通道兜底、信号源锁的秒级校验都靠它。

   > 想折腾电视**本体**（去广告 / 换极简桌面 / 修信号源键），见 [docs/xiaomi-system-tweaks.md](docs/xiaomi-system-tweaks.md)。

   > 下文所有 `media_player.living_room_tv` 请换成你自己的电视实体 ID；信号源列表、音量范围同理按你电视实际属性调整。

## 四、第一步：创建辅助元素（Helpers）

整套共用 **8 个辅助元素**，直接加进 `configuration.yaml`（或 UI 逐个建）。完整定义见 `helpers-example.yaml`。

```yaml
input_boolean:
  tv_source_lock:                 # 电视信号源锁定
  dian_shi_yin_liang_suo_ding:    # 电视音量锁定
  ben_ci_wei_dao_ji_shi_suo_ding: # 本次为倒计时锁定（手动锁不标记）
input_select:
  tv_lock_source:                 # 电视锁定信号源（options 按你电视 source_list 填）
input_number:
  er_tong_guan_kan_shi_chang:     # 儿童观看时长（分钟），填几倒计时几分钟，0=取消
  suo_ding_shi_chang:             # 自动解除锁定时长（分钟），0=一直锁到手动解
  dian_shi_yin_liang:             # 电视音量（上限）
timer:
  pin_dao_suo_ding_dao_ji_shi:    # 频道锁定倒计时
  pin_dao_suo_ding_jie_chu:       # 频道锁定解除倒计时
```

## 五、第二步：基础三道锁

### 5.1 音量上限锁

打开「电视音量锁定」后，「电视音量」数值即**上限**：可随意调小，超过就拉回。只认 0.5% 以上超限，避免拉回动作自己触发自己（死循环）。

```yaml
- id: tv_volume_lock
  alias: "[电视] 音量锁定（上限模式，超了拉回）"
  mode: single
  trigger:
    - platform: state
      entity_id: media_player.living_room_tv
      attribute: volume_level
  condition:
    - condition: state
      entity_id: input_boolean.dian_shi_yin_liang_suo_ding
      state: "on"
    - condition: template
      value_template: >-
        {% set target = states('input_number.dian_shi_yin_liang') | float(0) / 100 %}
        {% set cur = state_attr(trigger.entity_id, 'volume_level') %}
        {{ cur is not none and cur - target > 0.005 }}
  action:
    - service: media_player.volume_set
      target: { entity_id: "{{ trigger.entity_id }}" }
      data:
        volume_level: "{{ states('input_number.dian_shi_yin_liang') | float(0) / 100 }}"
```

> 面板放个音量滑条、停手 2 秒下发，见 `tv_lock_automations.yaml` 的 `tv_apply_volume`。

### 5.2 信号源锁定

**锁定生效立即强切**：开关一开就**无条件**切到锁定源（不先判断 `cur != want`，因为云 `source` 属性会停更，见[踩坑 2](docs/troubleshooting.md)）。云端集成指令偶发丢失，5 秒后补发一次（`tv_lock_engage_switch`）。

**换台拦截**：锁定期间被切走自动切回，云通道降为每 5 分钟兜底（`tv_source_lock`）——**千万别每分钟发**，会把小米云通道打爆导致遥控器失灵（[踩坑 15](docs/troubleshooting.md)）。真正的秒级兜底交给下面的 ADB 通道。

**ADB 增强校验（推荐）**：云 `source` 属性有缓存、还会停更，孩子打开电视内 App 时它仍报旧 HDMI → 锁形同虚设（[踩坑 13](docs/troubleshooting.md)、[踩坑 20](docs/troubleshooting.md)）。修法：用 Android TV 集成每 10 秒读电视**本地真实状态**（`dumpsys` + `settings`），不对就本地切回，完全不经过云：

```yaml
- id: tv_source_lock_adb
  alias: "[电视] 信号源锁定 ADB 增强校验"
  mode: single
  max_exceeded: silent
  trigger:
    - platform: time_pattern
      seconds: "/10"
  condition:
    - condition: state
      entity_id: input_boolean.tv_source_lock
      state: "on"
    - condition: template
      value_template: "{{ states('media_player.living_room_tv_adb') in ['playing','paused','idle','on'] }}"
    - condition: template
      value_template: "{{ states('input_select.tv_lock_source') in ['HDMI 1','HDMI 2'] }}"
  action:
    - service: androidtv.adb_command
      continue_on_error: true
      target: { entity_id: media_player.living_room_tv_adb }
      data:
        command: >-
          T={{ {'HDMI 1': 23, 'HDMI 2': 24}.get(states('input_select.tv_lock_source'), 0) }};
          R=$(dumpsys activity activities | grep -m1 mResumedActivity);
          case "$R" in *ExternalSourceActivity*)
          C=$(settings get global mitv.tvplayer.hdmi.last.source | tr -d '\r');
          [ "$C" = "$T" ] && exit 0;; esac;
          am start -a com.xiaomi.mitv.tvplayer.EXTSRC_PLAY
          -n com.xiaomi.mitv.tvplayer/.ExternalSourceActivity --ei input $T
```

> 命令回显看目标 `media_player` 的 `adb_response` 属性；`entity_id` 必须写 `media_player.*`，写 `remote.*` 会静默不执行（[踩坑 21](docs/troubleshooting.md)）。一次只能一个 adb 客户端连电视（[踩坑 22](docs/troubleshooting.md)）。要让 ADB 一直在线（重启不丢、运行时常开），见 [docs/keep-adb-alive.md](docs/keep-adb-alive.md)。

**锁 App（只锁信号源锁不住内容 App）**：只锁信号源 = 假锁——孩子从桌面打开云视听/B站，`source` 不变就不触发；而且锁回的 HDMI 若无信号会弹回桌面。做法：锁开就 `pm disable-user` 掉娱乐类 App，锁关 `pm enable` 恢复（全程可逆、不碰系统分区、不需 root）：

```yaml
- id: tv_app_lock_adb
  alias: "[电视] 锁定期间禁用娱乐 App"
  mode: single
  max_exceeded: silent
  trigger:
    - platform: state
      entity_id: input_boolean.tv_source_lock
    - platform: time_pattern
      minutes: "/2"        # 兜底对账，命令漏执行 2 分钟内自愈
  action:
    - service: androidtv.adb_command
      continue_on_error: true
      target: { entity_id: media_player.living_room_tv_adb }
      data:
        command: >-
          {% set apps = 'com.xiaodianshi.tv.yst com.ktcp.video com.tencent.qqmusictv com.ixigua.android.tv.wasu com.gitvdemo.video com.dangbeimarket com.cibn.tv' %}
          {% if is_state('input_boolean.tv_source_lock','on') %}
          for p in {{ apps }}; do pm list packages -e | grep -qx "package:$p" && pm disable-user --user 0 $p; done; echo APPS-LOCKED
          {% else %}
          for p in {{ apps }}; do pm list packages -d | grep -qx "package:$p" && pm enable $p; done; echo APPS-UNLOCKED
          {% endif %}
```

> 白名单只动娱乐包，永远不碰桌面/输入法/systemui；先查存在再动手（幂等）。找包名用 `adb shell pm list packages -3 -e`。

### 5.3 儿童观看定时锁

给孩子填「儿童观看时长」= 30 → 30 分钟后自动上锁；「自动解除锁定时长」填 30 → 再过 30 分钟自动解锁（填 0 = 一直锁，家长手动解）。**手动开的锁永不被自动解除**（用一个内部标记区分）。

涉及 5 条自动化（`tv_lock_countdown_start` / `..._cancel` / `..._finish` / `tv_lock_release_finish` / `tv_lock_unlock_cleanup`），完整 YAML 见 `tv_lock_automations.yaml`，逻辑：

- 填时长 → 启动 `timer`；改数字重计、填 0 取消；
- 倒计时结束 → 打开信号源锁定，若解除时长 >0 同时启动解除 `timer`；
- 解除倒计时结束且确为倒计时锁 → 自动解锁；手动解锁清标记 + 取消解除计时。

### 5.4 倒计时可暂停（关机暂停、开机继续）

HA 的 `timer` 是墙钟，电视关机也照走——孩子关电视出去玩，到点照样上锁。用 `timer.pause` / `timer.start`（不带 duration = 从剩余继续）补上：电视关机满 10 秒暂停观看类倒计时，开机继续。**惩罚/冷却倒计时（解除计时）按墙钟走，不暂停**（否则关电视就能赖掉惩罚）。

逻辑见 `tv_lock_automations.yaml` 的 `tv_timer_pause_when_off` / `tv_timer_resume_when_on`。所有开关机判据走 **ADB 实体**而非云实体（云 `state` 也会停更，[踩坑 23](docs/troubleshooting.md)）。

### 5.5 联动电视端 HaloTV 5.3 桌面（可选：自带题库 + 答题）

如果电视装了 [HaloTV 5.3](https://github.com/Null9797/halo-tv)（`app.halotv.launcher`）当桌面，可以让 HA 与本仓库的 `input_boolean.tv_source_lock` 对接它自带的儿童模式与答题系统。有两条路线：

**路线 A（推荐）：改包版 [`cbywyz/halo-tv-kids-ha`](https://github.com/cbywyz/halo-tv-kids-ha)——HA 直接秒弹题**

电视安装该仓库 Release 里的 `HaloTV-5.4.10-kids-ha-standard-jp.apk`（最新 `kids-v5.4.10`，基于官方 5.3、`versionCode=457`，固定签名覆盖安装不丢数据；**第一次从官方版切换需先卸载并备份**，步骤见其 [HA-INTEGRATION.md](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)）。它在官方 5.3 上加了一条 HA 答题桥，并提供以下能力：

- **随时秒弹**：`POST /api/kids/ha/quiz` 立刻弹出「趣味答题」，不管电视停在 HaloTV 桌面、屏保还是白名单 App / HDMI1 前台；不用再把 `breakEvery` 压到 1 分钟，也没有「停桌面不出题」「弹题瞬间恢复规则把题面清掉」的坑。答题通过照常走官方奖励逻辑（默认 5 题答对 4 题奖 10 分钟续看）。
- **指定一轮的出题参数**（表单可选，不传沿用电视当前设置）：`stage` 学段、`subject` 题型、`difficulty` 难度、`questionCount` 题量、`passCount` 过关数、`autoRead` 本轮是否自动朗读（`1|0`）。题型在内置题（`0` 综合 / `1` 数学 / `2` 英语 / `3` 古诗 / `4` 生活常识 / `5` 逻辑推理 / `6` 自然科学）之外，多了家长自定义的 `7` 大班第一学期（全套）、`8` 20 以内加减、`9` 声母认读、`10` 简单偏旁部首。**大班全套 = 家长大班 146 题 + 内置看图识物 25 + 数一数 79 = 250 题同一池**；自定义题型不分难度；综合只出内置题，不混家长库。
- **答错不跳题、错题重答不计分**：提交错误选项时顶部红字提示「答错了，再想一想，重新选一个答案吧！」（五语言），清空已选并留在本题重选，未选择时提交按钮保持禁用；只有本题第一次就答对计 1 分，先错后对只推进到下一题、不再加分，结果页按首次答对计分（「重新答题」重开一轮会重置错题状态）。
- **朗读默认手动、可切自动**：打开答题或换题保持安静，点电视上的「朗读」才播报；电视扫码设置页「答题快捷控制」与 HA 面板都可切换「自动朗读题目」（默认关，受限偏好 `quiz_auto_read` / `input_boolean.halotv_quiz_auto_read`，开启后每题首次显示自动朗读）；仍为百度 TTS、只申请音频焦点、**不改电视音量**。
- **收题**：`POST /api/kids/ha/quiz/dismiss`（带 `leave=1` 一次收起题面并退出儿童模式；不给奖励、不扣次数）；HA「退出答题」单步调用并立即刷新状态实体（实测约 0.4 秒收题）。
- **答题结束自动解除频道锁**：自动化 `halotv_quiz_unlock_source_lock`——答题过关领取奖励，或主动退出答题（HA「退出答题」/ 电视家长退出 / 扫码页退出）后自动关闭 `input_boolean.tv_source_lock`，恢复娱乐 App 与信号源；出题动作本身不动频道锁；家长在答题页手动加时（`allowUntil` 未到期）不触发。
- **固定 token / PIN**：首次生成 token 固定为 `d45w74hz`、启动恢复 PIN `0000`，已有 HA 配置与二维码不用改。
- **HA 侧改动**：`halotv_quiz_now` 调 `rest_command.halotv_quiz_trigger`（payload 追加 `autoRead`）后刷新实体；`halotv_quiz_dismiss` 固定 `payload: leave=1`，`halotv_quiz_exit` 单步调用并刷新实体（不再二次调 `halotv_kids_leave`）；新增 `input_boolean.halotv_quiz_auto_read`、`rest_command.halotv_quiz_auto_read`、自动化 `halotv_quiz_auto_read_sync`（HA 切换立即下发，电视 / 手机扫码页切换 2 秒内回写开关）与 `halotv_quiz_unlock_source_lock`；`rest` 传感器 `scan_interval: 2` 并追加属性 `quizAutoRead`；`input_select.halotv_quiz_subject` 新增 4 个自定义题型，自动化 `halotv_quiz_difficulty_label` 会同步难度文案（自定义题型显示「不分难度」）。

```yaml
input_boolean:
  halotv_quiz_auto_read:
    name: HaloTV 答题自动朗读
    icon: mdi:volume-high

rest_command:
  halotv_quiz_trigger:
    url: "http://192.168.8.103:8790/d45w74hz/api/kids/ha/quiz"
    method: POST
    headers:
      X-Aerial-Pin: "0000"          # 建议改为 !secret halotv_pin
    payload: "stage=5&subject=7&difficulty=0&questionCount=5&passCount=4&autoRead=0"
    content_type: "application/x-www-form-urlencoded"
  halotv_quiz_dismiss:
    url: "http://192.168.8.103:8790/d45w74hz/api/kids/ha/quiz/dismiss"
    method: POST
    headers:
      X-Aerial-Pin: "0000"
    payload: "leave=1"
    content_type: "application/x-www-form-urlencoded"
  halotv_quiz_auto_read:
    url: "http://192.168.8.103:8790/d45w74hz/api/kids/ha/quiz/auto-read"
    method: POST
    headers:
      X-Aerial-Pin: "0000"
    payload: "autoRead={{ '1' if is_state('input_boolean.halotv_quiz_auto_read', 'on') else '0' }}"
    content_type: "application/x-www-form-urlencoded"
```

完整配置、备份 / 恢复与验收判据见 [HA-INTEGRATION.md](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。

**5.4.6 增补（2027-01-01）：AI 接入 + 答题成长报告**

- **电视端 AI 接入**：`设置 → 手机 → AI 接入` 出 6 位一次性配对码 + 二维码（5 分钟有效、输错 10 次作废、已接入不自动换码）；手机扫码打开 `http://<电视IP>:8790/<token>/ai?pair=CODE` 填 API 地址 / Key / 模型，电视先探测 `<base>/models` 通过才用 Keystore 加密保存（明文 Key 不回显，只给尾号 `…4836`）。凭证不内置 APK。新增接口 `GET /ai`、`/api/ai/status`、`POST /api/ai/pair`（凭码免 PIN）、`/api/ai/config|test`（需 PIN）、`/api/tv/launch`（需 PIN，只启动桌面普通应用）。
- **HA 自动配对**：`/config/llm_agent/tv_ai_pair.py` 每 15 秒检查电视，发现新码就把飞书智能体（`extended_openai_conversation`）的 base / key / model 自动填给电视；`sensor.halotv_ai_access` 报 `已接入 baipiao` 等状态。写给电视的网关默认 `http://192.168.8.11:3065/v1`（旁路由 8.11 转发到 NAS 3065，电视实测约 **0.15s**），公网 `https://wb.2582580.xyz/v1` 备用（1.0–1.9s）；NAS 的 ZeroTier 地址 `192.168.192.66` 电视不可用（明文白名单 + 无路由）。
- **答题成长报告 + 自适应调参**：`quiz_stats.py` 每轮结束记录成绩、推送飞书成长段（`sensor.halotv_quiz_growth`），并按规则改下一轮设置——连续 2 轮 ≥95% 换题型 + 升难度 + 加题量（5→10→15→20→30），<80% 降难度，<60% 减题量；**出题仍是电视内置 + 家长题库，不是 LLM 现场出题**。
- **HA 面板**：「总览 → 小米电视」新增 `HaloTV · AI 接入` 面板（状态 / 模型 / 网关 / Key 尾号 / 配对码 / 刷新按钮 / 折叠说明）。⚠️ `custom:seagull-panel` 的 `{{ }}` 是前端 JS 表达式而不是 Jinja，必须写 `{{ attr('sensor.halotv_ai_access','model') || '—' }}`，写 `state_attr()` / `{% if %}` 不报错但会显示空白或漏出源码。

原理、接口表、网关换算、面板模板坑与验收清单见 [docs/halotv-54-ai-quiz-growth.md](docs/halotv-54-ai-quiz-growth.md)，配置片段见 [`halotv-54-example.yaml`](halotv-54-example.yaml)。

**5.4.7 / 5.4.8 / 5.4.9 增补（2027-01-01）：AI 智能出题（LLM 现场出题）+ 答题页标题随题型变 + 儿童模式退出收口；5.4.10（2027-01-02）桌面会话心跳直推 HA（Phase 2）**

- **原来的按原来的、AI 的按 AI 的**：原「HaloTV 儿童答题」面板与 `halotv_quiz_*` 实体 / 脚本 / 自动化一字未改（内置题 0–6、幼儿题 11–15、家长题 7–10）；新增独立的粉色面板 **「HaloTV · AI 智能出题」**（`input_select.halotv_ai_topic` / `halotv_ai_count` → 按钮「AI 出题（推到电视）」→ 约 10–30 秒电视自己弹题；另有「清空 AI 题库」）。
- **电视端题型 16「AI 智能出题」**（5.4.7，`versionCode 454`）：题目来自独立 AI 题库（`AiQuizStore`，上限 200 题，不混内置题 / 家长题，答完照常推飞书与计入成长统计）；新接口 `POST /api/kids/ha/ai-bank`（`questions=<JSON>` 整批替换 / `clear=1` 清空，需 PIN）；`/api/state` 的 `kids` 多 `aiQuiz={count,updated}`，`quizSubjects` 多 `[16,"AI 智能出题"]`。
- **HA 侧 `ai_quiz.py`**（与 `tv_ai_pair.py` 同一个 `extended_openai_conversation` 网关）：`gen <count> <topic_b64>` 现场生成→校验→重排选项→写电视 AI 题库→用 `subject=16` 开考（`passCount=round(0.8n)`，`autoRead` 原样沿用电视当前设置）；`sensor.halotv_ai_quiz` 报「正在出题…」→「AI 题库 n 题 · 主题 · Lx 档名 · p/n 过关 · MM-dd HH:mm」。
- **答题页标题不再写死**（5.4.8，`versionCode 455`）：综合仍显示「趣味答题」；出「数一数」「识图」「数学」「大班第一学期（全套）」等具体题型时显示对应题型名（长名自动缩排 17–32px）；AI 智能出题显示「智能出题」。
- **堵死电视端退出儿童模式 / 加时**（5.4.9，`versionCode 456`）：答题页右上角「家长」按钮**保留**，但 Kids 模式下输对 PIN 后只显示「请在家长手机上操作」+「退出儿童模式或增加观看时间，请让家长在手机上的 HA 面板或飞书里操作。」+「返回」；控制中心 Kids 页同步只留提示、无退出入口（Elders 模式不变）。退出 / 加时改由家长手机 HA 面板或飞书操作。
- **修改家长密码**（5.4.9）：电视设置里已设 PIN 时第二个芯片由「开启」变「修改密码」（旧 PIN → 新 PIN 两遍，不关 Kids；儿童模式运行中设置入口仍被锁，可先手机端退出或用接口）；新接口 `POST /api/kids/pin`（`X-Aerial-Pin` = 旧 PIN，form `new=<4 位>`，可选 `arrows=1`）→ `{"saved":true|false}`。本机已把出厂 `0000` 轮换为新 4 位密码（明文不入库），HA `configuration.yaml` 9 处 `X-Aerial-Pin` 与 `ai_quiz.py` / `quiz_stats.py` 默认值已同步并重启。
- **AI 智能出题自适应难度 L1–L5（2027-01-02 加，只改 HA 侧，不用重装电视）**：电视端题型 16 不分难度，改由 HA 侧档位注入出题提示——**L1 启蒙（大班）→ L2 一年级 → L3 二年级 → L4 三年级 → L5 挑战**，每个档位对 7 个主题各带一份出题口径（如数学：10 以内加减 → 20 以内 → 表内乘除 / 两步应用 → 万以内 / 分数初步 → 四则混合 / 鸡兔同笼）。每轮 AI 答题结束 `quiz_stats.py report` 结算一次：**本轮全对或连续 2 轮 ≥95% 升一档（L5 封顶），正确率 <80% 降一档（L1 保底），80%–94% 保持**；不换题型、不改电视难度 / 题量 / 过关数（`changes: {}`）。档位存 `/config/llm_agent/ai_quiz_level.json`（共享模块 `ai_quiz_levels.py`），`sensor.halotv_ai_quiz` 增属性 `level / level_label / level_name`，粉色面板加「当前难度」行，飞书成长段加 `🧭 AI 难度档位：Lx …（本轮升档/降档/保持）`；`ai_quiz.py level [set N]` 可查 / 手动设档，`quiz_stats.py level-sync` 可按历史重算（上线时用 2027-01-01 15:49 那轮 5/5 回放，已初始化为 **L2 一年级**）。
- **桌面会话心跳直推 HA（5.4.10，`versionCode 457`，Phase 2）**：电视端新增 `TvSessionReport.kt`——桌面真正 resumed 且亮屏才开会话，`start` 立即推、每 30s `heartbeat`（`elapsed_s` 单调钟累计）、离开 / 熄屏 / 切模式 / 销毁推 `stop`（`pause / screen_off / stop / mode_change`）；直推独立 webhook `halotv_tv_session_20270102_8c4f7a2e9b1d6a30`（不带 PIN，主 `192.168.3.222:8123`、备 `192.168.8.11:8123`），断网本地 `SharedPreferences("tv_session_report")` 队列（≤120 条）恢复补发；`GET /api/state` 增 `session={active,sid,startAt,elapsed,mode,queued,updatedAt}`。HA 侧 `configuration.yaml` 加 `shell_command.tv_time_ingest`、`automations.yaml` 加 `halotv_tv_time_session_ingest`（webhook → `tv_time.py ingest` → 立即 `homeassistant.update_entity` 刷新三实体）；`tv_time.py` 推送优先：push 新鲜（≤90s）时 probe 不开段、遗留 probe 截断为 `push_takeover`（改用心跳推送），账本按 push 区间防御去重，`show` 二选一不双计。实测装后拉起桌面即推 `start`、被切走 `stop(pause)` 落两段 `source=push`（6.8s / 1.5s）；2027-01-02 00:44–00:50 电视空闲后补测三项全过：① 连续亮屏 99.4s，30s 心跳使 `active_push.last_elapsed_s` `0.0 → 30.001 → 60.001` 且 `active_probe=null` 不双计；② `input keyevent 223` 熄屏落 99.4s `screen_off` 段、在线实体置 off；③ `settings put global http_proxy 127.0.0.1:9` 断网后 `queued=1`、恢复并 `onPause` 后补发 69.5s `pause` 段（`queued` 回 0）；`today_seconds` 831.7→1001.0（+169.3s）、sessions 5→8 精确对齐，恢复 Kids（`mode_change` 105.7s）+ 熄屏（kids 27.4s `screen_off`）后最终 `today_seconds=1134.1 / sessions=10 / state 19`。详见 [docs/tv-time-ledger.md](docs/tv-time-ledger.md) 与 [`halo-tv-kids-ha` HA-INTEGRATION.md §11](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。

两套怎么区分、接口表、`ai_quiz.py` 子命令、自适应难度（第 3.1 节）、面板与验收记录见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md)。

**路线 B：原版 5.3 零改包**

不换官方 APK，只用 5.3 自带的局域网管理接口（`http://<电视IP>:8790/<token>/api/...` + `X-Aerial-Pin` 请求头；HA 用 `rest` 读状态、`rest_command` 下发 `kids/start`、`kids/leave`、`kids/config`）：

- **分工**：HA 仍是总开关（信号源锁 / 定时 / 配额 / 作业模式 / 周报）；HaloTV 负责桌面白名单、连续观看计时、弹 `QuizPanel` 与答题解锁。
- **触发方式**：必须**主动进入**儿童模式（不存在「普通桌面看满 X 分钟自动切儿童模式」）；进入后连续观看满 `breakEvery`（默认 30 分钟）才弹 5 道题，答对 4 题奖 10 分钟续看。桌面 / 屏保 / 息屏不计时。
- **题库**：5.3 支持最多 6 套 / 1000 题，自建题库可为幼小启蒙（20 以内加减 + 声母认读 + 简单偏旁），通过 `POST /api/kids/questions`（5.3 改为 POST-only，需 PIN 与 `revision` 乐观锁）上传。
- **一键出题**：原版 5.3 标准版没有直接弹题 API，靠把 `breakEvery` 临时压到 1 分钟实现；且**只有白名单 App / HDMI1 播放源前台连续观看约 1 分钟才弹题**，停在桌面 / 屏保 / 原生桌面时 `watching=false` 永远不出题。**别在弹题瞬间恢复 30 分钟**（会触发 `chooseRules` 重置 usage 把答题锁清掉），应延迟 11 分钟恢复；「立即出题」脚本也不要碰频道锁。
- **白名单归电视端**：HA 所有 `/api/kids/config` 命令**都不传 `allowed`**，否则会把电视设置页的白名单覆盖掉；旧的「ADB 禁用娱乐 App」自动化应停用（已停用），由 HaloTV 桌面白名单接管。

原版零改包方案的完整原理、接口表、题库格式、YAML、面板按钮与验收清单见 [docs/halotv-53-integration.md](docs/halotv-53-integration.md)；可直接粘贴的配置在 [`halotv-53-example.yaml`](halotv-53-example.yaml)。

## 六、进阶玩法（概览）

基础三道锁已经够日常用；想要「每天能看多久、什么时段能看、能不能讨价还价」的精细管控，看 [docs/advanced.md](docs/advanced.md) —— 里面有每日配额、分时段四档模式、续杯（再看 5 分钟）、每周周报的完整机制、对应 `tv_lock_automations.yaml` 段落索引与避坑。

> 一句话记住最关键的一条：**定时解锁一定要加「当前不是作业模式 / 配额未用尽」条件**，否则作业模式会被定时解锁悄悄破掉。

## 七、面板卡片建议

放一张 entities 卡，家长一个界面全搞定：

```yaml
type: entities
title: 📺 电视家长管控
entities:
  - entity: input_boolean.tv_source_lock
    name: 信号源锁定
  - entity: input_select.tv_lock_source
    name: 锁定信号源
  - entity: timer.pin_dao_suo_ding_dao_ji_shi
    name: 观看倒计时
  - entity: input_number.er_tong_guan_kan_shi_chang
    name: 儿童观看时长(分)
  - entity: timer.pin_dao_suo_ding_jie_chu
    name: 锁定剩余时间
  - entity: input_number.suo_ding_shi_chang
    name: 自动解除时长(分)
  - entity: input_boolean.dian_shi_yin_liang_suo_ding
    name: 音量锁定
  - entity: input_number.dian_shi_yin_liang
    name: 音量上限
```

进阶做完后加一排一键按钮（`看 30 分钟` / `作业模式` / `睡眠模式` / `今晚自由` / `再看 5 分钟`，对应 `scripts-example.yaml` 的 5 个脚本）。功能多了建议单独建个仪表盘挂侧栏。

> 小技巧：`timer.*` 实体直接放上卡片，前端每秒刷新自带倒计时跳动，比模板卡省事。给家人用的「❓ 使用说明」弹窗（Bubble Card）写法见 `tv_lock_automations.yaml` 顶部注释。

### 睡眠模式只熄屏待机，遥控器不留关机键（2026-12-31 起）

- **睡眠模式仅手动开启**：移除了原 `tv_mode_night_auto`（每晚 22:30 自动进入），任何时间都不再自动把电视锁进睡眠态；早晨 07:00 恢复常规（`tv_mode_morning_auto`）保留。
- **绝不关机，只熄屏待机**：`tv_mode_sleep` 与 `tv_sleep_enforce` 均通过 `androidtv.adb_command` 下发 `input keyevent KEYCODE_SLEEP`（或 `26`），电视进入 `mWakefulness=Asleep`，**不调用 `media_player.turn_off`**。真关机会断掉网络 ADB，信号源锁、App 锁、熄屏守护与远程维护全部失效。
- **遥控面板删掉「关机」键**：只留「开机 + 息屏待机（+ 音量）」，配置示例见 [`tv-remote-example.yaml`](tv-remote-example.yaml)。


## 八、详细文档（避坑 & 电视本体折腾）

- 🚀 [进阶玩法（每日配额 / 分时段 / 续杯 / 周报）](docs/advanced.md) —— 基础三道锁之上的精细管控，完整机制 + yaml 索引。
- 🔌 [让 ADB 一直可用](docs/keep-adb-alive.md) —— 固化 persist 端口 + 三步验收 + 单会话陷阱，信号源锁 / App 锁的 ADB 通道前提。
- 📌 [踩坑记录（23 条）](docs/troubleshooting.md) —— 云通道丢指令、`source` 缓存、0.5% 死区、Jinja `{{ set }}` 坑、ADB 单会话、`remote.*` 静默不执行、云 `state` 停更……排错前先翻。
- 🔧 [小米电视系统级折腾](docs/xiaomi-system-tweaks.md) —— 去广告（28 包禁用）、Aerial 极简桌面、信号源键修复、personalDNSfilter 兜底（已废弃说明保留）。全部走 ADB、可逆。
- 🎯 [HaloTV 5.3 桌面 × HA 联动](docs/halotv-53-integration.md) —— 原版零改包接通自带儿童模式与题库：出题逻辑、HTTP 接口、题库格式、白名单防覆盖、一键出题与延迟恢复；**改包版 [`halo-tv-kids-ha`](https://github.com/cbywyz/halo-tv-kids-ha)** 让 HA 直接秒弹题并可指定题型 / 难度 / 题量 / 过关数（大班 250 题、错题重答不计分、朗读手动 / 自动切换、答题结束自动解除频道锁），见 [5.5 节路线 A](#55-联动电视端-halotv-53-桌面可选自带题库--答题)；原版示例 [`halotv-53-example.yaml`](halotv-53-example.yaml)。
- 🤖 [HaloTV 5.4.6 增补：AI 接入 + 答题成长](docs/halotv-54-ai-quiz-growth.md) —— 电视「AI 接入」扫码配对（一次性码 / 二维码、`/api/ai/*`、凭证不内置、Keystore 加密、只回显尾号）；HA `tv_ai_pair.py` 自动把飞书智能体的 base / key / model 填给电视，网关走旁路由 `192.168.8.11:3065`（实测 ~0.15s，公网备用）；答题成长报告 + 自适应调参规则；`sensor.halotv_quiz_growth` / `sensor.halotv_ai_access` 与「小米电视」页 `HaloTV · AI 接入` 面板（含 `seagull-panel` 模板是 JS 不是 Jinja 的坑）。示例 [`halotv-54-example.yaml`](halotv-54-example.yaml)。

- 🧠 [HaloTV 5.4.7 / 5.4.8 增补：AI 智能出题 + 动态标题](docs/halotv-54-ai-quiz.md) —— 原来那套（内置 / 幼儿 / 家长题）怎么按原来用、AI 那套怎么用（独立粉色面板「HaloTV · AI 智能出题」、`input_select.halotv_ai_topic|count`、`script.halotv_ai_quiz_now|clear`、`sensor.halotv_ai_quiz`）；电视端题型 16 与 `POST /api/kids/ha/ai-bank`；HA `ai_quiz.py`（`show/gen/draft/level/clear`，复用 `tv_ai_pair` 的网关凭据，`autoRead` 原样沿用）；**AI 自适应难度档位 L1–L5**（第 3.1 节：连续答对 / 连续 2 轮 ≥95% 升档、<80% 降档，`ai_quiz_levels.py` + `ai_quiz_level.json`，只调出题提示不动电视）；5.4.8 标题规则（综合=趣味答题、具体题型=题型名、AI=智能出题）与实测记录；5.4.9 电视端退出收口 / 设置改 PIN / `POST /api/kids/pin` 见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md) 第 7 节。

- 🧩 [斐讯 T1 盒子：HaloTV 儿童答题 / AI 智能出题（HA 遥控面板）](docs/t1-remote-quiz.md) —— `tv-remote` 的「T1 盒子」视图新增独立面板（克隆小米电视 12 区块结构，实体全换 T1 专属 `t1_*` / `halotv_t1_*`）：内置题库出题（`rest_command.t1_quiz_*`）、AI 智能出题（`shell_command.t1_ai_*`，状态目录 `/config/llm_agent/t1/`，`TV_AI_NO_HOST_MAP=1` 直连 `192.168.3.222:3065`）、档位锁定 / 降一档 / 清空自定义；`ai_quiz_gen_bg.sh` 支持 `AI_QUIZ_LOG`、`tv_ai_pair.py` 支持 `TV_AI_NO_HOST_MAP`；含 `shell_command` 必须 `/bin/sh -c` 包环境变量的坑、`rest` YAML 实体命名坑（`sensor.halotv_t1_kids_state`）与实测记录。

- ⏱️ [电视真实在线时长账本（Phase 1 双门槛 + Phase 2 心跳直推）](docs/tv-time-ledger.md) —— 取代「媒体实体在线就每分钟 +1」的旧口径：Phase 1 以 HaloTV 桌面前台（8790）+ 屏幕亮着（HA 媒体实体）双门槛 + `llm_agent/tv_time.py` 账本 + 新实体 `binary_sensor.tv_desktop_online` / `sensor.tv_online_today` / `sensor.tv_last_session`，旧 `input_number` 同步喂真；Phase 2 由 HaloTV 5.4.10 电视端直推 `start / 30s heartbeat / stop`（独立 webhook 不带 PIN、断网队列补发、`/api/state.session`），HA 推送优先、probe 让位 `push_takeover` 不双计；备份 `*.bak-tvtime-20270101-232406`、`*.bak-tvk-sync-20270101-233659`、`*.bak-tvtime2-20270101-235902`。

## 九、更新日志
- **2027-01-02（下午·163：斐讯 T1 盒子 HA 遥控器接入 HaloTV 儿童答题 + AI 智能出题）** 用户指出 `tv-remote` 里 T1 的遥控器还没像小米电视那样能直接控制出题。在 `t1` 视图末尾新增第 5 块面板「HaloTV T1 儿童答题」（`mdi:book-open-variant`，12 blocks：内置题库选择器 + 立即出题/退出答题、T1 状态行、AI 档位/主题/题量/自定义要求 + AI 出题/清空 AI 题库/应用难度/降一档/清空自定义、`sensor.t1_ai_quiz` / `sensor.t1_ai_access`、折叠帮助 ×2），原 4 块 T1 遥控 panel 逐字节未动、小米电视视图未动。T1 专属后端（全部在 NAS `/vol1/docker/homeassistant/config`，reload 生效**未重启 HA**）：`input_boolean.t1_quiz_auto_read`、`input_select.t1_quiz_subject|difficulty|question_count|pass_count`、`input_select.t1_ai_topic|count|level`、`input_text.t1_ai_custom_topic`；`rest_command.t1_quiz_trigger|dismiss|auto_read`（打 T1 `192.168.3.135:8790/d45w74hz/api/kids/ha/*`）；`shell_command.t1_ai_quiz_gen|clear`、`t1_ai_level_set|auto|up|down`；`rest` YAML 状态 `binary_sensor.halotv_t1_kids_active` / `sensor.halotv_t1_kids_state`（**entity_id 由 name 生成，带 `halotv_` 前缀**）；`command_line` 传感器 `sensor.t1_ai_quiz`（5s）/ `sensor.t1_ai_access`（15s）；8 个脚本 `script.t1_quiz_now|t1_quiz_exit|t1_ai_quiz_now|t1_ai_quiz_level_set|t1_ai_quiz_level_apply|t1_ai_quiz_level_down|t1_ai_quiz_custom_clear|t1_ai_quiz_clear`；2 个自动化 `t1_quiz_difficulty_label`（题型切换难度选项）与 `t1_quiz_auto_read_sync`（`sensor.halotv_t1_kids_state` state + HA start 触发，面板开关走 `rest_command.t1_quiz_auto_read`）。AI 出题状态独立目录 `llm_agent/t1/`（`AI_QUIZ_STATE_DIR`），`ai_quiz_gen_bg.sh` 支持 `AI_QUIZ_LOG`，`tv_ai_pair.py` 支持 `TV_AI_NO_HOST_MAP=1`（T1 直连 `192.168.3.222:3065`，不做 8.11 替换）。两个坑：① HA `shell_command` 直接 exec 不经 shell，`VAR=x cmd` 会报 `FileNotFoundError: 'AI_QUIZ_STATE_DIR=…'`，必须整串 `/bin/sh -c 'VAR=… cmd'`；② `rest` YAML 的 `unique_id` 不进 entity_id，`name` 决定实体 ID，脚本/自动化引用是 `halotv_t1_*`。实测全过：立即出题（T1 `subject=0 q=5 pass=4 active=true lock=break autoRead=true`）、退出答题（`active=false`）、识图（难度选项自动变「不分难度」，T1 `subject=11`）、AI 出题约 24s 完成（`subject=16`，状态「AI 题库 5 题 · 综合 · L1 启蒙 · 4/5 过关」）、应用 L2 / 降一档 / 恢复自动、自定义清空、清空 AI 题库；T1 已恢复原设置（`active=false subject=11 q=5 pass=2 difficulty=0 autoRead=true`），小米电视实体/配置未动。备份 `configuration.yaml / scripts.yaml / automations.yaml / llm_agent/ai_quiz_gen_bg.sh / llm_agent/tv_ai_pair.py` 的 `.bak-t1remote-20270102-163748` 与 `.storage/lovelace.tv-remote.bak-t1quiz-20270102`。详见 [docs/t1-remote-quiz.md](docs/t1-remote-quiz.md)。
- **2027-01-02（上午·152/153：断网测试残留代理导致「电视没网」的收尾修复）** 用户报电视连不上网、重启电视也没用；查系统网络（eth0 CONNECTED & VALIDATED、DNS/路由、ping 网关/外网/Open-Meteo）全通，HaloTV 自身 `/api/state` / 天气 / `/api/ai/test` 也正常，首轮曾误判只是 ADB 掉线。真因：Phase 2 ③ 断网测试 `settings put global http_proxy 127.0.0.1:9` 后只 `settings delete global http_proxy`，Android 8.1 实际把代理存在 `global_http_proxy_host=127.0.0.1` / `global_http_proxy_port=9`（删 `http_proxy` 回 `Deleted 0 rows`），重启电视也不清，且删键不会通知 `ConnectivityService` 刷新内存代理；云视听小电视等走系统代理的 App 全连 `127.0.0.1:9` 报 `ECONNREFUSED`（`NetworkErrorReport`），HaloTV 不走系统代理所以一切看似正常。修复：delete `global_http_proxy_host/port/exclusion_list` + `global_proxy_pac_url` → `settings put global http_proxy :0` 触发刷新 → 再 delete `http_proxy`/host/port，确认 `settings list global | grep -i proxy` 无 host/port；`logcat -c` 后重开云视听，新进程无任何 `127.0.0.1:9` 报错、稳定前台，`adb disconnect` 后 HA `media_player.android_tv_192_168_8_103=paused` 可用。详见 [docs/tv-time-ledger.md](docs/tv-time-ledger.md)「断网测试的收尾坑」与 [`halo-tv-kids-ha` HA-INTEGRATION.md §11.5](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-02（凌晨·149：AI 出题非受检主题改「答案原文」匹配）** 用户反馈 AI 智能出题「明明选了正确的也判错」；查 00:20 那轮「常识」L1 10 题有 6 题模型给的 `answer` 下标指错（过马路→书包、蜜蜂→石头、闻气味→耳朵、中秋→汤圆、饭前→画画、爱护图书→撕掉书页），孩子那轮 6/10 未过关；根因是 140 机械校验只覆盖识图/识水果/识物/数一数 4 个受检主题，其它主题仍盲信模型整数下标。改 `llm_agent/ai_quiz.py`：① `build_prompt` 要求模型返回 `"answer":"正确选项原文"`（逐字复制 options 中正确项，不写 A/B/C/D 或数字下标）；② 删 `parse_answer()`，新增 `resolve_answer(value, choices)` 仅接受字符串、按选项原文匹配（精确 / `casefold` 唯一匹配），数字/字母/匹配不上返回 None；③ `normalize()` 非受检主题改用 `resolve_answer`，解析失败整题丢弃由 `generate()` 补题，重排选项后仍写 `answer=choices.index(correct)`（电视端协议不变），受检 4 主题仍走 `ai_quiz_levels.expected_choice()`。验证：离线单测 T1–T6 全过；真网关 `draft 10 常识 L1` 10/10、`draft 5 科学小问号 L2` 5/5 全对。部署：备份 `ai_quiz.py.bak-answertext-20270102-010201`，覆盖后 26,337 B SHA256 `3920e70f…`，覆盖即生效无需重启 HA；电视 AI 题库已整批替换为已校验的 10 题常识 L1（`saved=true count=10 updated=1798822928277`），旧错题库备份 `ai_quiz_last_questions.bad-answer-20270102-0020.json`。详见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md) §3.4 与 [`halo-tv-kids-ha` HA-INTEGRATION.md §8.4](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-02（凌晨·Phase 2 / kids-v5.4.10：桌面会话心跳直推 HA）** 电视端 HaloTV 5.4.10（`versionCode=457`，APK 7,376,667 B，SHA256 `e26eaa42…`，Release `kids-v5.4.10`，日本机构建 6m54s）：新增 `TvSessionReport.kt`，桌面 resumed 且亮屏才开会话，`start` / 30s `heartbeat`（单调钟 `elapsed_s`）/ `stop`（`pause` / `screen_off` / `stop` / `mode_change`）直推独立 webhook `halotv_tv_session_20270102_8c4f7a2e9b1d6a30`（不带 PIN，主 `192.168.3.222:8123`、备 `192.168.8.11:8123`），断网本地 `SharedPreferences` 队列（≤120 条）恢复补发；`MainActivity` 全生命周期挂钩 + 网络恢复 flush；`/api/state` 增 `session` 字段。HA 侧新增 `shell_command.tv_time_ingest` 与自动化 `halotv_tv_time_session_ingest`（webhook → `tv_time.py ingest` → 立即刷新三实体，queued/20），`tv_time.py`（50,927 B，`a440f6f2…`）`http_probe` 认 `session.active`、push 新鲜（≤90s）时 probe 不开段并把遗留 probe 截断为 `push_takeover`、`_collect_day` 防御去重、`show` 二选一；备份 `*.bak-tvtime2-20270101-235902`，`check_config []`，重启 564 实体。电视覆盖安装 5.4.10（`pm install -r`），`kids` 配置与装前一致（仅 `usedMin` 8→10）；实测拉起桌面推 `start`、切走推 `stop(pause)`，账本落两段 `source=push`（6.8s / 1.5s，`sensor.tv_last_session`「桌面暂停」），`active_probe=null` 不双计；离线单测新增 3 组全过。长会话 30s heartbeat / 熄屏 `screen_off` / 断网补发因电视当时正被家人使用未抢屏，待空闲补测。详见 [docs/tv-time-ledger.md](docs/tv-time-ledger.md) 与 [`halo-tv-kids-ha` HA-INTEGRATION.md §11](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-02（凌晨·Phase 1 电视真实在线时长账本，HA 侧，不改 APK）** 用户指出 HA 电视在线时长不准，应以 HaloTV 桌面进入为准。旧 `tv_watch_minutes_acc` 按 `media_player` 每分钟 +1 导致虚高（723 分钟，熄屏也涨）。新增 `llm_agent/tv_time.py`（纯标准库，`probe`/`show`/`tick`/`ingest`，`tv_time_sessions.jsonl` 账本 + `tv_time_state.json` + `flock` + 原子写 + 单调时钟 + 跨 00:00 拆段）：在线 = ① 8790 `/api/state` 通（HaloTV 桌面前台）**且** ② HA REST 媒体实体 `media_player.android_tv_192_168_8_103` ∈ `playing/paused/idle/on`（屏幕亮；令牌读 `llm_agent/.ha_token` 600，不入库）。`configuration.yaml` 新增 `binary_sensor.tv_desktop_online`(15s)、`sensor.tv_online_today`(30s，`min`/measurement，含 `today_seconds / yesterday_minutes / kids_min / headline ...`)、`sensor.tv_last_session`(30s)；`automations.yaml` 改 `tv_watch_minutes_acc`（账本→`jin_ri_yi_guan_kan` 同步）、`tv_quota_enforce`（读 `sensor.tv_online_today`）、`tv_daily_reset`（00:01:30，按 `yesterday_minutes` 日结）、`tv_weekly_report` 原样；另修 `tv_halotv_kids_sync` 只保留 `dian_shi_pin_dao_suo_ding` 触发，去掉媒体实体 `unavailable→paused` 与 `homeassistant start` 触发（这两条会把儿童模式误退）。实测 23:32–23:36：亮屏开段、58.2s 分钟同步 1、熄屏 `screen_off` 103.5s、恢复 Kids 段 `mode=kids` 45.5s、全天 149s/2 段/`kids_min=1`、`ben_zhou_lei_ji_guan_kan` 1225→0；离线单测全过；`check_config []`，重启 563 实体正常。详见 [docs/tv-time-ledger.md](docs/tv-time-ledger.md) 与 [`halo-tv-kids-ha` HA-INTEGRATION.md §10](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。

- **2027-01-01（深夜·141 / kids-v5.4.9：堵死电视端退出儿童模式 / 加时 + 修改家长密码）** 孩子知道答题页右上角「家长」按钮的 PIN 会自己退出儿童模式；按用户选的「保留按钮 + 堵死退出」改电视端 5.4.9（`versionCode=456`，`HaloTV-5.4.9-kids-ha-standard-jp.apk` 7,373,290 字节，SHA256 `006f3e44…`，Release `kids-v5.4.9`）：① Kids 模式输对 PIN 只显示「请在家长手机上操作」+「返回」，不再有加时 / 今天不限 / 退出儿童模式（Elders 不变）；② 控制中心 Kids 页去掉退出入口；③ 设置新增「修改密码」（Verify 旧 PIN → Create 两遍，不关 Kids）；④ 新接口 `POST /api/kids/pin`（旧 PIN 放 `X-Aerial-Pin`，`new=<4 位>`，`arrows=1` 为 UDLR）。同时把出厂 `0000` 轮换为新 4 位密码（明文不入库），同步 HA `configuration.yaml` 9 处 `X-Aerial-Pin` + `llm_agent/ai_quiz.py` / `quiz_stats.py` 默认值并重启（备份 `*.bak-pin549-20270101-225314`）；实测旧 `0000` 被拒（`pinRight:false`）、新 PIN `unlock:true`、HA `rest_command.halotv_quiz_trigger` 用新 PIN 正常弹题、`dismiss(leave=0)` 后 `active=true / quizSubject=16 / quizAutoRead=true`；与装前快照 diff `kids` 仅 `usedMin` 增长。详见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md) 第 7 节与 [`halo-tv-kids-ha` HA-INTEGRATION.md §9](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。

- **2027-01-01（深夜·140：识图/识水果/识物/数一数 正确答案机械校验）** 家长反馈识图题选「帽子」被判错；真网关复测复现 `图中是什么东西？ 🥕` 正确项「胡萝卜」被模型 `answer=2` 标成「土豆」。改：`ai_quiz_levels.expected_choice()` 按 `_PIC_PAIRS/_FRUIT_PAIRS/_COUNT_PAIRS` 白名单机械算正确选项（emoji 去掉 U+FE0F 比较，数一数按重复个数算 `N 个`）；`ai_quiz.normalize(rows, seen, topic)` 对 `VERIFIABLE_TOPICS`（识图/识水果/识物/数一数）不再信任模型 `answer`，正确项在选项里就强制改下标，算不出或缺失就丢弃整题让 `generate()` 补题；其它主题逻辑不变；每轮题目另存 `ai_quiz_last_questions.json` 备查。验收：`test_140_offline.py` + `test_139_offline.py` 全过，真网关 `draft 10 识图 L1` 10/10 核对全对。备份 `llm_agent/ai_quiz.py.bak-aiq140-20270101-2215`、`ai_quiz_levels.py.bak-aiq140-20270101-2215`（覆盖即生效，无需重启 HA）。详见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md) §3.3。
- **2027-01-01（深夜·139：AI 难度手动锁定 + 自定义题目要求 + 飞书可调档）** 用户问飞书智能体「能不能手动降档、能不能指定弹出什么题」，被回「无法手动调档，只能答错降档」。改：① `ai_quiz_level.json` 增 `pinned`；`ai_quiz.py level set N|"L2 一年级"|up|down|auto`，`set/up/down` 手动锁定（`source=manual`），`auto` 恢复自动；`quiz_stats.py decide()` 遇 `pinned` 强制 `hold`（本轮成绩不调档，成长段写「🧭 AI 难度档位：Lx（手动锁定，本轮成绩不调档）」），`level-sync` 跳过，自动改档才清锁；`sensor.halotv_ai_quiz` 增 `level_pinned / level_mode / level_reason`，headline 按当前档位现算。② 新增 `input_text.halotv_ai_custom_topic`（≤80 字，优先于 16 主题下拉）+ `input_select.halotv_ai_level`（自动 / L1–L5）；`script.halotv_ai_quiz_now` 支持 `topic` / `count` / `level`，`topic` 优先级：传参 > 自定义要求 > 主题下拉。③ 新脚本 `halotv_ai_quiz_level_set|level_apply|level_down|custom_clear`、自动化 `halotv_ai_level_sync_select`（实体 ID `automation.dian_shi_ai_nan_du_xia_la_gen_sui_dang_qian_dang_wei`，修重启后下拉回 initial）；粉色面板 rows 加难度下拉/自定义输入框，按钮加「应用难度 / 降一档 / 清空自定义」。④ 飞书提示词升 **v4b（8137 字 md5 `0ac90f06958a4a7bcc216636b5af55f8`）**，新暴露 6 个实体；坑：该 custom 组件 `execute_service_single()` 要求脚本调用 `service_data` 必须带 `"entity_id":["script.xxx"]`（且已暴露），否则报 `One of 'entity_id', 'area_id', or 'device_id' is required`。实测：离线单测 `ALL_OK`；真网关 `draft` 自定义「20以内加减法」L2 出 3 题；飞书「把 AI 出题难度降到 L2」9.3s、「恢复到自动调档」17.8s、「把自定义题目要求设成 20 以内加减法」5.9s 全部成功；用户在手机面板实际点出新控件出题成功（21:28:18 10 题找规律）。最终档位设为 **L2 一年级（手动锁定）**。详见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md) 第 3.2 节及 [`halo-tv-kids-ha` HA-INTEGRATION.md §7](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-01（深夜·136/137 修复：AI 出题后台化/换主题、主题 7→16、飞书 token 重试、面板不旋转）** ① AI 出题改由新增的 `llm_agent/ai_quiz_gen_bg.sh` 用 `setsid` 后台跑（HA `shell_command` 硬 60 秒超时，15 题会被杀；日志 `ai_quiz_gen.log`，超 200KB 截尾），`ai_quiz.py` 锁记 pid、新请求 SIGTERM→1.5s→SIGKILL 接管上一轮（换主题立刻生效、旧题作废），`show` 自动把死 pid 判为「AI 出题中断（可重新出一轮）」；`halotv_ai_quiz_now` 调完 shell 后 `delay 2s` 再刷传感器（脚本 `mode: single`，换主题至少隔 2 秒再点）。② `cn_im_hub` 飞书 `api.py`：token 缓存 TTL 7000→5400、`asyncio.Lock` 防并发、识别 token 失效码/文案，首次失败清缓存重取并重试一次（修「答完题没推飞书」；19:37 报告已补发，19:58:41 修复后第一份自动报告也送达：第 9 轮识图 5/5、累计 91.0%，AI 档位 L2→L3）。③ AI 主题 7→**16**：新增 古诗 / 科学小问号 / 认一认 / 找规律 / 数一数 / 识图 / 识水果 / 识物 / 猜谜语，`ai_quiz_levels.py` 每档 L1–L5 各带 9 个学段口径（识图/识水果/识物 `图中是什么…？ <emoji>` 电视显示大图，数一数数同一 emoji 个数，猜谜语文字谜面；79 对 emoji/名称对照过电视 `QuizEmojiArt.ART` 与 `QuizKidTopics`）；飞书智能体提示词升 v3（6409 字，17:xx 的说明里写的 7 主题已过时）。④ `www/seagull-panel.js`（`www/` 与 `www/community/seagull-panel/` 两份）去掉运行中按钮图标的 `spin` 动画、`pointer-events: none` 和 `el.disabled=true`，所有遥控面板按钮随时可点（懒人资源 `/local/*` 有 31 天强缓存，已把 Lovelace 资源 URL 从 `seagull-panel.js?v=20261231.9` 升到 `?v=20270101.1`，客户端重新加载一次页面即拉新文件）。真机实测：19:57:50 逻辑 5 题 → 19:57:54 切识图 → 19:58:12 完成（17.9s）。详见 [`halo-tv-kids-ha` HA-INTEGRATION.md §6](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-01（晚·v2，飞书智能体意图判断 + 用法问答）** 修「只发『孩子答题』被当成出题指令、往电视弹了 5 题」：提示词加【先判断是不是在问，别抢着动手】——提到孩子答题/答题情况/答题记录只读成长汇报、不调 `halotv_quiz_now`/`halotv_ai_quiz_now`，明确说“开始/立即/出题/用 X 主题出 N 道 AI 题”才出题，有副作用动作拿不准先反问；另加【功能说明】，可直接问智能体「AI 智能出题怎么使用」「和儿童答题有什么区别」「难度怎么升」，能答面板路径/7 主题/题量/独立题库/标题「智能出题」/L1–L5 升降规则/清空不清档位。prompt 4483→6044 字（v2 md5 `b454176b…`）。详见 [`halo-tv-kids-ha` HA-INTEGRATION.md §5](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-01（晚，飞书智能体增强，HA 侧）** HA 里的飞书智能体（`extended_openai_conversation`，模型 `baipiao`）喂了一轮：conversation 暴露实体 72→**98**（新增油价 8、电费 4 户×6、天气、室内空气、手机定位、洗衣机状态、厂门统计、答题成长/AI 档位、`input_select.halotv_ai_topic|count` 与 12 个脚本含 `tv_mode_*` / `halotv_ai_quiz_now`；撤掉电脑开关、涂鸦插座、断路器、电视睡眠与空调内部杂项开关）；提示词 1458→4483 字补全实体对照表+控制语法+红线（并修正门磁实体为 `binary_sensor.men_ci_contact`）；`temperature 0.5→0.3`、`max_tokens 1500→4096`（推理模型坑）、`max_function_calls_per_conversation 10→12`。实测飞书里能答油价/电费/天气/定位/孩子答题成长/AI 难度，能开关办公室灯、查空调温度，拒绝「把胖虎的电脑插座断电」；详见 [`halo-tv-kids-ha` 的 HA-INTEGRATION.md §5](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **2027-01-02（AI 智能出题自适应难度 L1–L5，纯 HA 侧）** AI 智能出题不再固定低年级口径：新增共享模块 `llm_agent/ai_quiz_levels.py`（档位 L1 启蒙 / L2 一年级 / L3 二年级 / L4 三年级 / L5 挑战，每档 7 个主题各带学段出题口径）与档位文件 `ai_quiz_level.json`；`quiz_stats.py report` 对 AI 轮结算档位（本轮全对或连续 2 轮 ≥95% 升一档、正确率 <80% 降一档、其余保持、L1/L5 封顶保底、空轮不动；不换题型、不改电视设置），`ai_quiz.py gen` 按当前档位出题并支持 `level [set N]` / `draft … [level]`；`quiz_stats.py` 新增 `level-sync`（按历史 AI 轮回放，上线时用 15:49 那轮 5/5 初始化到 **L2 一年级**）。`sensor.halotv_ai_quiz` 增 `level/level_label/level_name`，粉色面板加「当前难度」行与「难度自适应」说明，飞书成长段加 `🧭 AI 难度档位`、`🎯 下一轮` 显示 `AI 智能出题 · L2 一年级`；自动化 `halotv_kids_quiz_report` 同步题型条件加 `in options` 成员校验（避免 AI 标签不在下拉选项里报错）。验收：离线规则单测 + 真实网关 `draft`（L2 算术 / 反义词 / 单词 / 常识；L5 鸡兔同笼 / 成语 / 时态 / 科学）均过校验；详见 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md) 第 3.1 / 5.1 节。
- **2027-01-01（kids-v5.4.8：AI 智能出题 + 动态标题）** 5.5 节路线 A 升到 `kids-v5.4.8`（`versionCode=455`，`HaloTV-5.4.8-kids-ha-standard-jp.apk`；含未单独发版的 5.4.7 / 454）：电视端新增题型 16「AI 智能出题」与独立 AI 题库（`AiQuizStore`，200 题上限，接口 `POST /api/kids/ha/ai-bank`，`/api/state` 的 `kids.aiQuiz` / `quizSubjects` 17 项），答题页标题随本轮题型变——综合「趣味答题」、数一数 / 识图 / 数学 等显示题型名、AI 显示「智能出题」（`quiz_title_ai`，长名 AutoSize 17–32px）；HA 新增 `ai_quiz.py`（调大模型现场出新题推电视）＋ `sensor.halotv_ai_quiz`、`input_select.halotv_ai_topic|count`、`shell_command.halotv_ai_quiz_gen|clear`、脚本 `halotv_ai_quiz_now|clear` 与独立的「HaloTV · AI 智能出题」面板；`quiz_stats.py` 对题型 16 只记录不自动调参。新增 [docs/halotv-54-ai-quiz.md](docs/halotv-54-ai-quiz.md)，[`halotv-54-example.yaml`](halotv-54-example.yaml) 同步补齐。
- **2027-01-01（kids-v5.4.6：AI 接入 + 答题成长）** 5.5 节路线 A 升到 `kids-v5.4.6`（`versionCode=453`，`HaloTV-5.4.6-kids-ha-standard-jp.apk`）：电视端新增「AI 接入」扫码配对（`/ai` + `/api/ai/*`，6 位一次性码 5 分钟有效，凭证不内置、Keystore 加密、只回显尾号）；HA 新增 `tv_ai_pair.py` 自动配对与 `sensor.halotv_ai_access`、`sensor.halotv_quiz_growth` 答题成长报告 + 自适应调参（连 2 轮 ≥95% 换题型 / 升难度 / 加题量，<80% 降难度，<60% 减题量；规则引擎，非 LLM 现场出题），「小米电视」页新增 `HaloTV · AI 接入` 面板。新增 [docs/halotv-54-ai-quiz-growth.md](docs/halotv-54-ai-quiz-growth.md) 与 [`halotv-54-example.yaml`](halotv-54-example.yaml)。网关定稿：电视走 `http://192.168.8.11:3065/v1`（旁路由转发，实测 ~0.15s），公网 `https://wb.2582580.xyz/v1` 备用（1.0–1.9s）。
- **2026-12-31（睡眠模式 & 遥控收口）** 睡眠模式改为**仅手动开启**，移除每晚 22:30 自动进入的 `tv_mode_night_auto`；`tv_mode_sleep` 与 `tv_sleep_enforce` 不再关机，统一走 ADB `KEYCODE_SLEEP` / `input keyevent 26` 熄屏待机，保住 ADB 调试不断线；遥控器删除「关机」键，只保留「开机 + 息屏待机」，新增 [`tv-remote-example.yaml`](tv-remote-example.yaml)。

- **2026-12-26（kids-v5.3.9）** 5.5 节路线 A 同步改包版 kids-v5.3.9：答错不跳题（顶部红字提示并留在本题重选）、错题重答不计分（只计首次答对）；朗读默认关闭，点电视「朗读」才播报，电视扫码页与 HA 面板可切换自动朗读（`quiz_auto_read` / `POST /api/kids/ha/quiz/auto-read` / `input_boolean.halotv_quiz_auto_read` 双向同步）；HA「退出答题」改为 `dismiss` 带 `leave=1` 单步并立即刷新实体（实测约 0.4 秒）；新增自动化 `halotv_quiz_unlock_source_lock`，答题过关或主动退出答题后自动解除 `input_boolean.tv_source_lock`（家长加时未到期不触发）。
- **2026-12-26（改包版接入）** 5.5 节补充改包版路线：`cbywyz/halo-tv-kids-ha`（kids-v5.3.8）支持 HA `POST /api/kids/ha/quiz` 随时秒弹题，并可指定学段 / 题型 / 难度 / 题量 / 过关数，`/dismiss` 收题；新增家长自定义题型（大班第一学期全套 = 家长 146 题 + 内置看图识物 25 + 数一数 79 = 250 题）、题量精简为 5–100 / 答完本题型 / 无限制、答题朗读；原版零改包方案保留为路线 B。
- **2026-12-26（晚）** 修正 HaloTV 5.3 联动：HA 所有 `kids/config` 不再传 `allowed`（防覆盖电视端白名单）；「立即出题」不再误开频道锁；延迟恢复不再依赖频道锁；停用旧 ADB 禁用娱乐 App 自动化；文档补充桌面不计时与改包秒弹落点。
- **2026-12-26** 新增 HaloTV 5.3 桌面联动方案（零改包）：`docs/halotv-53-integration.md` + `halotv-53-example.yaml`；覆盖 5.3 出题逻辑、POST-only 题库接口、幼小启蒙题库（146 题）、一键出题与延迟恢复自动化。
- **2026-10-27** 修「电视关机后还在计时」（云 `state` 也停更，判据换 ADB 实体）；信号源锁 ADB 校验 30s→10s；删除广告拦截看门狗；周报「本周累计」含今日；禁用名单补 CIBN 酷喵（共 7 个娱乐包）；新增「锁 App」。
- **2026-10-26** Aerial 接管桌面 + 系统包精简 28 个 + 去广告收口。

## Star 历史

如果这篇教程帮你省了折腾时间，欢迎点个 Star ⭐ 也欢迎 Issue 交流。

---

## 相关教程 · 互推

- [ha-auto-gate](https://github.com/cbywyz/ha-auto-gate) — Home Assistant 自动回家开门：网关 FDB + SSID 反查 + webhook 秒级触发完整部署教程（含架构图与排障手册）
- [ipzan-ha-checkin](https://github.com/cbywyz/ipzan-ha-checkin) — 品赞每周金币签到 + 出口 IP 白名单自动同步 · Home Assistant 完整部署教程（含面板配图、架构图与操作记录）
- [ha-qqmusic-checkin](https://github.com/cbywyz/ha-qqmusic-checkin) — QQ 音乐超级会员福利站每日签到 · Home Assistant 完整部署教程
- [ha-midea-hualing-ac](https://github.com/cbywyz/ha-midea-hualing-ac) — Home Assistant 接入美的 / 华凌空调完整教程
- [ha-hualing-fan-broadlink](https://github.com/cbywyz/ha-hualing-fan-broadlink) — Home Assistant 接入华凌风扇：红外学码 + 遥控面板 + 编码库
- [gree-yapqf-broadlink-smartir](https://github.com/cbywyz/gree-yapqf-broadlink-smartir) — 格力空调 + 博联 RM Mini 3 + Home Assistant SmartIR 完整部署教程
- [phicomm-aircat-m1](https://github.com/cbywyz/phicomm-aircat-m1) — 斐讯悟空 M1 空气检测器 Home Assistant 本地复活集成
- [phicomm-t1-android-tv](https://github.com/cbywyz/phicomm-t1-android-tv) — 斐讯 T1 盒子接入 Home Assistant：ADB 遥控与中文输入
- [hisense-vidaa-tv-optimize](https://github.com/cbywyz/hisense-vidaa-tv-optimize) — 海信 VIDAA 电视优化实录：开启 ADB、去广告、桌面与性能调优
- [jdcloud-re-sp-01b-flash](https://github.com/cbywyz/jdcloud-re-sp-01b-flash) — 京东云无线宝一代刷官方 OpenWrt 并设为 AP 中继模式教程
- [jdcloud-nezha-ax3000-rescue](https://github.com/cbywyz/jdcloud-nezha-ax3000-rescue) — 京东云 AX3000 刷机变砖与救砖完整实录
- [tmall-genie-cc7-flash](https://github.com/cbywyz/tmall-genie-cc7-flash) — 天猫精灵 CC7 刷机全流程：BROM、解锁、分区备份与精简
