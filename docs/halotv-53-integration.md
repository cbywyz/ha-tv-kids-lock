# HaloTV 5.3 桌面 × HA 儿童锁联动（零改包 / 自带题库 + 答题）

> 2026-12-26 在小米电视 `192.168.8.103`（`MiTV_ASTP0` / mulan）上实测通过。
> 电视端桌面：`app.halotv.launcher` **HaloTV 5.3**（`versionCode=442`，主 Activity `app.orchard.tv.MainActivity`）。
> 全程**零改包**：不改桌面 APK、不重签名，只用 5.3 自带的局域网管理 HTTP 接口。
> 配套可粘贴 YAML 见仓库根目录 [`halotv-53-example.yaml`](../halotv-53-example.yaml)。

---

## 0. 一句话结论

**HA 负责「总开关 + 信号源 + 自动化」，HaloTV 负责「桌面白名单 + 连续观看计时 + 弹题 + 答题解锁」。**
两边通过 5.3 的 `http://<电视IP>:8790/<token>/api/...` 互通；把 `input_boolean.tv_source_lock` 打开即进儿童模式，关闭即退出。

不要再同时依赖旧版「ADB 禁用娱乐 App」当主要强制手段——HaloTV 5.3 自己有白名单和桌面锁定，`keep_adb=true` 时 Guard 还能在 ADB 掉了以后把 5555 拉回来（需 `WRITE_SECURE_SETTINGS`）。

---

## 1. 分工边界（先弄清谁管什么）

| 层 | 谁管 | 具体 |
|---|---|---|
| 电视外 | HA `input_boolean.tv_source_lock` | 总开关；信号源强切 HDMI1、ADB 10s 校验、定时锁、每日配额、作业模式、续杯、周报（本仓库基础篇 + 进阶篇） |
| 电视内 | HaloTV 5.3 `Restricted` / `KidsWatch` | 儿童模式开关、白名单 App / 信号源播放器、连续观看计时、连续看满阈值后锁屏弹 `QuizPanel`、答题判定、奖励续看时长 |
| 桥接 | HA `rest` + `rest_command` + 自动化 | 把总开关同步到 `/api/kids/start` / `/api/kids/leave`；把 `/api/state` 转成 HA 传感器与按钮 |

**关键认知：不存在「普通桌面上看满 X 分钟自动切进儿童模式」。**
必须**主动进入**儿童模式（点桌面「儿童模式」/ `POST /api/kids/start` / `POST /api/kids/config(enabled=1)` / 开机自动进入 `startupKind`），进入之后才按观看时长自动锁屏或弹答题。

---

## 2. 5.3 出题逻辑（源码级，别再猜）

对应源码：`guard/KidsWatch.kt`、`settings/Restricted.kt`、`ui/home/KidsMode.kt`、`ui/home/QuizPanel.kt`、`ui/home/QuizBank.kt`、`ui/home/QuizHistory.kt`。

1. **计时条件**（`KidsWatch.kt`）：
   `Restricted.active && interactive && !homeInFront && !AerialDream.showing && Restricted.lock == null`
   且前台是白名单 App / 信号源播放器 / 已收录 App。
   → **停在 HaloTV 桌面、屏保、息屏、待机都不计时**；tick 10s，用量 tick 2s。
2. **触发条件**（`Restricted.kt` / `KidsTime.advance`）：
   连续观看 `continuousMs >= breakEvery * 60_000`，且 `breakRequiresQuiz=true`，写入 `KidsLock.Break(Long.MAX_VALUE)`（**无倒计时，必须答题解锁**）。
3. **题面挂载**（`KidsMode.kt`）：
   `current is KidsLock.Break && current.untilMs == Long.MAX_VALUE && !granting` 时挂 `QuizPanel`。
4. **抽题**（`QuizBank.round`）：
   每轮 `quizQuestionCount`（默认 5），优先抽自建题库里 `QuizHistory` 未出过的题，不足再按 `quizStage=5（启蒙）` / `quizSubject=0（综合）` 从内置 8106 题补齐。
5. **通过条件**（`QuizRenewals.kt`）：
   默认 **5 题答对 4 题**，奖励 `quizRewardMax=10` 分钟续看；`quizDailyLimit=-1` 不限每日答题次数。

> 排查「怎么不弹题」：先看 `GET /api/diagnostics` 里 `active` / `watching` / `due_in_ms` / `lock` / `route`。
> `due_in_ms` 还有二十多分钟是正常的；`route=on_home` 表示在桌面，不计时。
> 题面是 Compose/AndroidView 渲染，`uiautomator dump` **抓不到题面文本**，别误判成「没弹」，直接 `screencap` 看画面。

---

## 3. 零改包 HTTP 通道

### 3.1 地址与鉴权

电视桌面「手机扫码设置」页给出形如 `http://192.168.8.103:8790/d45w74hz/` 的地址：

- `PORT=8790`，若被占用依次尝试 `8790..8799`（`PhoneServer.kt` / NanoHTTPD）。
- `d45w74hz` 是实例 token；**覆盖安装 5.3 后 token 不变**，若轮换需同步改 HA 里所有 URL。
- `X-Aerial-Pin: 0000` 请求头。`/api/kids/config` 在「儿童模式已激活」时也需要该头；题库接口始终需要。
- 建议后面把 PIN 迁到 `secrets.yaml`，别明文放 `configuration.yaml`。

### 3.2 常用接口

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/state` | 返回 `kids.active` / `kids.lock` / `kids.breakEvery` 等，给 HA `rest` 传感器用 |
| GET | `/api/diagnostics` | `watching` / `due_in_ms` / `lock` / `route` / `quiz_due` / `guard_bound`，排查首选 |
| POST | `/api/kids/config` | `kind=kids&enabled=1&block=1&breakRequiresQuiz=1&breakEvery=30&breakMinutes=5&allowed=...` |
| POST | `/api/kids/start` | 主动进入儿童模式（无需 PIN） |
| POST | `/api/kids/leave` | 退出儿童模式（需 PIN） |
| POST | `/api/kids/allow` | `minutes=N` 或 `minutes=`（到当天结束），需 PIN |
| POST | `/api/kids/unlock` | 家长解锁答题锁 |
| POST | `/api/kids/questions` | **5.3 改为 POST-only**（GET 404），表单 `action=list/bank/edit/remove/save/select`，需 PIN 与 `revision` 乐观锁 |

`allowed` 白名单示例（只留 HDMI1）：`input%3Acom.droidlogic.tvinput%2F.services.Hdmi1InputService%2FHW5`（URL 编码后的 `input:com.droidlogic.tvinput/.services.Hdmi1InputService/HW5`）。

---

## 4. 自建题库（大班启蒙难度）

5.3 限制（`ParentQuizStore.kt`）：最多 **6 套题库 / 总 1000 题**，单库 `questions` JSON ≤ 524288 字符，表单 ≤ 2MB；
`prompt` ≤ 56 字符且去重，`options` 2~4 个、每个 ≤ 18 字符且互不重复，`answer` 为 0-based 下标。

已上线 3 套题库（默认 `selected=0`）：

| 题库 | 题数 | 内容 |
|---|---|---|
| `幼小启蒙·加减声母偏旁` | 146 | 20 以内加减 60 + 声母认读 26 + 简单偏旁 60 |
| `声母认读专项` | 26 | 看带拼音的常见字选声母；声母/单韵母辨析 |
| `简单偏旁专项` | 60 | 15 个最常见偏旁的名称、字形、例字 |

难度严格控在**大班第一学期**：只留 15 个最常见偏旁（单人旁、三点水、提手旁、木字旁、草字头、口字旁、日字旁、女字旁、提土旁、言字旁、火字旁、宝盖头、反犬旁、足字旁、鸟字旁）；声母覆盖 b~w 23 个但只考「爸 bà 的声母是？」这类。**不做**声母表顺序、拼读、声调、平翘舌概念、拆字、复韵母；含双偏旁的歧义字（和、秋、安、阳、想）从选项池剔除。

写入协议示例（Python 标准库）：

```python
import json, urllib.parse, urllib.request
BASE = 'http://192.168.8.103:8790/d45w74hz/'
HEAD = {'X-Aerial-Pin': '0000', 'Content-Type': 'application/x-www-form-urlencoded'}

def post(body):
    data = urllib.parse.urlencode(body).encode()
    req = urllib.request.Request(BASE + 'api/kids/questions', data=data, headers=HEAD, method='POST')
    return json.loads(urllib.request.urlopen(req, timeout=20).read().decode())

rev = str(post({'action': 'list'})['revision'])
questions = [{'prompt': '“爸 bà”的声母是？', 'options': ['m', 'l', 'b', 'p'], 'answer': 2}]
r = post({'action': 'edit', 'revision': rev, 'enabled': '1', 'selected': '0',
          'index': '0', 'name': '声母认读专项',
          'questions': json.dumps(questions, ensure_ascii=False)})
# 每成功一次 revision +1；新增题库用 index == 当前题库数；切换用 action=select&selected=N
```

---

## 5. HA 接入（完整可粘贴配置见 `halotv-53-example.yaml`）

- `rest`：每 8 秒轮询 `/api/state`，产出 `binary_sensor.halotv_kids_active` 与 `sensor.halotv_kids_state`（中文状态：未进入儿童模式 / 休息中/待答题 / 儿童模式运行中 / 今日时长已满 / 不在允许时段 / 答题次数已用完，并带完整 `json_attributes`）。
- `rest_command`：`halotv_kids_enter` / `halotv_kids_start` / `halotv_kids_leave` / `halotv_kids_allow` / `halotv_kids_questions_save` / `halotv_quiz_arm` / `halotv_quiz_restore`。
- 自动化 `tv_halotv_kids_sync`：`input_boolean.tv_source_lock` 变化 → 进/出儿童模式。
  ⚠️ 原版带 `media_player.android_tv_192_168_8_103` 的 `playing/paused/idle/on` 条件；**电视休眠或该实体 unavailable 时不会同步**。这是「一键出题」第一版失败的根因，所以按钮脚本必须直接调 `rest_command.halotv_kids_enter` + `halotv_kids_start`，别绕自动化。
- 脚本 `script.halotv_quiz_now`（立即出题）：开总开关 → `halotv_kids_enter` → `halotv_kids_start` → `halotv_quiz_arm`（`breakEvery=1`），约 1 分钟后弹题。
- 脚本 `script.halotv_quiz_exit`（退出答题）：`halotv_kids_leave` → `halotv_quiz_restore`（`breakEvery=30`）。
- 自动化 `halotv_quiz_auto_restore`：`sensor.halotv_kids_state` 变为「休息中/待答题」后延迟 **11 分钟** 调 `halotv_quiz_restore`，`mode: restart`。

---

## 6. 两个必踩的坑（写进源码注释了）

### 坑 1：弹题瞬间恢复 30 分钟会把题面清掉

`Restricted.chooseRules()` 里只要 `breakEvery` 变化，就会执行：

```kotlin
val next = if (sessionChanged) usage.copy(allowUntil = 0, breakUntil = 0, continuousMs = 0, quizBudget = 0L)
```

`KidsWatch.poke()` 随后重算 `lockNow()` → `breakUntil=0` 让 `KidsLock.Break` 消失，**刚弹出的 `QuizPanel` 几秒就没了**。而且改规则还会清掉答对 4 题刚赚到的 `allowUntil`（10 分钟奖励）。

✅ 正确做法：**弹题时不动规则**，等 11 分钟（4/5 答题 + 10 分钟奖励走完）再恢复 `breakEvery=30`；或者家长点「退出答题」时统一恢复。

### 坑 2：`wait_for_trigger` 等 HA 传感器不可靠

`sensor.halotv_kids_state` 是 8 秒轮询，状态跳变/超时容易让脚本提前收尾。让 `halotv_quiz_now` 在 `halotv_quiz_arm` 之后直接结束，恢复逻辑交给独立延迟自动化（见上）。

### 坑 3：`scripts.yaml` 顶层缩进

脚本键必须 **0 空格缩进**。追加到已有脚本后面时多留 2 空格会变成上一个脚本的非法子选项，HA 报 `not a valid option at 'halotv_quiz_now'`，脚本实体 404。改完用 `yaml.safe_load` 校验 top-level key 数再重载。

---

## 7. 面板按钮

电视视图里加一块 `custom:seagull-panel`（或任意按钮卡调这两个 script）：

```yaml
- title: HaloTV 儿童答题
  icon: mdi:quiz-outline
  tone: blue
  span: 2
  blocks:
    - type: text
      text: >-
        **HaloTV 5.3 · {{ states('sensor.halotv_kids_state') }}**
        自建题库：幼小启蒙·加减声母偏旁（146 题） · 每轮 5 题 / 答对 4 题奖 10 分钟。
    - type: buttons
      cols: 2
      size: sm
      items:
        - icon: mdi:quiz-outline
          label: 立即出题
          tone: blue
          service: script.turn_on
          data: { entity_id: script.halotv_quiz_now }
        - icon: mdi:lock-open-variant-outline
          label: 退出答题
          tone: green
          service: script.turn_on
          data: { entity_id: script.halotv_quiz_exit }
```

标准 HA `button` 卡等价写法：

```yaml
type: horizontal-stack
cards:
  - type: button
    tap_action:
      action: call-service
      service: script.turn_on
      data: { entity_id: script.halotv_quiz_now }
    name: 立即出题
    icon: mdi:quiz-outline
  - type: button
    tap_action:
      action: call-service
      service: script.turn_on
      data: { entity_id: script.halotv_quiz_exit }
    name: 退出答题
    icon: mdi:lock-open-variant-outline
```

---

## 8. 验收清单

1. `GET /api/state` 的 `kids.enabled=true`；`GET /api/kids/questions(action=list)` 显示 3 套题库、`enabled=true, selected=0`。
2. HA 切 `input_boolean.tv_source_lock = on` → 电视 `kids.active=true`；`off` → `kids.active=false`（连续 3 轮）。
3. 电视停在数据线播放（HDMI1），`GET /api/diagnostics` 中 `watching=true`、`due_in_ms` 递减。
4. 点「立即出题」→ `breakEvery=1` → 约 60~80 秒 `lock=break` → 电视画面出现「趣味答题」5 题，**并保持不消失**；`screencap` 确认题面。
5. 11 分钟后 `halotv_quiz_auto_restore` 把 `breakEvery` 恢复 30；或点「退出答题」立即恢复且 `kids.active=false`。
6. 电视重启 / ADB 掉了：HaloTV 白名单与锁桌面不依赖 ADB；`keep_adb=true` 时 Guard 可拉回 5555（见 [keep-adb-alive.md](keep-adb-alive.md)）。

---

## 9. 如果一定要「点一下秒弹」

5.3 标准版**没有** `POST /api/kids/quiz`，`ConfigReceiver` 的 `kids_continuous_minutes` 等诊断捷径要求 `BuildConfig.DIAG`，标准版忽略。零改包下只能把 `breakEvery` 临时压到 1 分钟，等一个 10s tick 触发。

真要字面「秒弹」，只能 fork [Null9797/halo-tv](https://github.com/Null9797/halo-tv) 在 `PhoneServer.kt` 增加 `POST /api/kids/quiz`（直接置 `KidsLock.Break(Long.MAX_VALUE)` + `KidsWatch.poke()`）并云构建。注意现装官方签名与自构建不同，需卸载重装（会丢本地配置与题库，需重新导入）或取得原签名。
