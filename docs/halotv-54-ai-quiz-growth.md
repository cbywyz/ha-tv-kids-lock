# HaloTV 5.4.6 × HA 增补：AI 接入（扫码配对）+ 答题成长报告 / 自适应调参

> 2027-01-01 在小米电视 `192.168.8.103`（HaloTV 5.4.6 / `versionCode=453`）实测通过。
>
> **后续版本**：5.4.7（454）新增「AI 智能出题」（题型 16，LLM 现场出新题）；5.4.8（455）答题页标题随题型变（综合「趣味答题」/ 具体题型显示题型名 / AI「智能出题」）。本篇的规则引擎自适应调参对 AI 轮不换题型、不改电视难度/题量；**2027-01-02 起 AI 轮改走独立的难度档位 L1–L5 自适应**（全对或连续 2 轮 ≥95% 升一档、<80% 降一档，只调给模型的出题提示，详见 [halotv-54-ai-quiz.md](halotv-54-ai-quiz.md) 第 3.1 节）。
>
> APK 与 HA 侧脚本（`tv_ai_pair.py`、`quiz_stats.py`）都在 [`cbywyz/halo-tv-kids-ha`](https://github.com/cbywyz/halo-tv-kids-ha)，Release 见 [`kids-v5.4.6`](https://github.com/cbywyz/halo-tv-kids-ha/releases/tag/kids-v5.4.6)；接线总表见该仓库 `HA-INTEGRATION.md`。本文是教程侧的速查版，配置片段见 [`halotv-54-example.yaml`](../halotv-54-example.yaml)。

这篇解决两件事：

1. **电视端不用 ADB 也能被接管**：在电视「AI 接入」里扫码，把 HA 飞书智能体在用的网关地址 / Key / 模型一次性填进电视；凭证不内置 APK，由 HA 自动配对，或手机扫码手填。
2. **答题不再只是弹题**：每轮答题结束，HA 记录成绩并推一份「成长报告」到飞书，同时按规则自动调下一轮的题型 / 难度 / 题量。

---

## 一、电视端：AI 接入（扫码配对）

入口：电视 **设置 → 手机 → AI 接入**。未接入时卡片自动显示 6 位一次性配对码 + 手机二维码：

- 码 5 分钟有效、单次有效；输错 10 次当前码作废；
- 已接入后不再自动出码（轮询不会刷新配对码），只有点「刷新配对码」或「断开接入」才换码；
- 手机扫码打开 `http://<电视IP>:8790/<token>/ai?pair=CODE`，填 **API 地址 / Key / 模型** 后提交，全程不用遥控器打字。

保存前的硬校验（不过不保存）：

1. 地址必须是 `http` / `https`、≤255 字符；Key 非空 ≤512；模型非空、不含空格、≤100；
2. 电视直连 `GET <base>/models`（`Authorization: Bearer <key>`，connect 4s / read 6s，不跟随重定向）：
   - 连不上 → `连接网关失败: …`；
   - HTTP 非 200 → `网关返回 HTTP <code>`；
   - 返回了模型列表但其中没有刚填的模型 → `网关可用但模型 <model> 不在列表里（例如: …）`；
   - **探测失败不消耗配对码**，码仍有效，改对了再交。
3. 通过后才写入：Key 用 Android Keystore AES/GCM 加密保存（失败回落私有 SharedPreferences）；任何接口、页面、日志都只回显尾号 `key_tail`（如 `…4836`）。

### 接口速查

| 接口 | 权限 | 作用 |
|---|---|---|
| `GET /ai?pair=CODE` | 凭码 | 手机配对页 |
| `GET /api/ai/status` | 无 | `paired / base_url / model / key_tail / paired_at / test_ok / tested_at / pair_active / pair_ttl`；仅 `pair_active` 时附 `pair_code / pair_expires_in` |
| `POST /api/ai/pair` | **凭一次性码，免 PIN** | 提交 `base_url / api_key / model`，成功即保存并作废该码 |
| `POST /api/ai/config` | `X-Aerial-Pin` | 改地址 / 换 Key / `clear=1` 断开；**`api_key` 留空表示保留原 Key**；同样先 probe 再保存 |
| `POST /api/ai/test` | `X-Aerial-Pin` | 重新探测当前网关，返回 `ok / error` 并更新 `test_ok / tested_at` |
| `POST /api/tv/launch` | `X-Aerial-Pin` | `key=<应用 key>` 启动桌面普通应用（`source / folder / shortcut` 均为空才允许，`input:` 之类非法目标拒绝） |

无 PIN 调 `/api/ai/config`、`/api/ai/test`、`/api/tv/launch` 一律返回 `kidsLocked: true`；`/api/state` 多了 `ai` 对象（字段同上）。

---

## 二、HA 侧：自动配对 + 网关换算

`/config/llm_agent/tv_ai_pair.py`（纯标准库，HA `command_line` 传感器每 15 秒跑一次 `auto`）：

- 读电视 `/api/state` 的 `ai`：不支持 → `电视版本不支持 AI 接入`；不可达 → `电视离线`；
- 发现 `pair_active` 且配对码变了 → 从 `/config/.storage/core.config_entries` 的 `extended_openai_conversation`（就是飞书智能体在用的那一套）取 `data.base_url` / `data.api_key` / subentry 的 `chat_model`；
- 经 `tv_facing_base()` 换算成电视能访问的地址后 `POST /api/ai/pair`，结果写 `tv_ai_last.json`；
- 传感器 headline：`已接入 <模型>` / `等待配对` / `配对失败: …` / `未接入` / `电视离线` / `电视版本不支持 AI 接入`。

也可手动配对：`shell_command.halotv_ai_pair`（`code=ABC123`）→ `tv_ai_pair.py pair <code>`；查状态 `tv_ai_pair.py status`。环境变量：`TV_AI_BASE`（默认电视地址）、`TV_AI_STATE_DIR`、`TV_AI_STORAGE`、`TV_AI_TV_BASE`（强制指定写给电视的网关地址）。

### 网关地址（电视 → 网关）—— 2027-01-01 定稿

| 用途 | 地址 | 说明 |
|---|---|---|
| HA 自用（`extended_openai_conversation`） | `http://192.168.3.222:3065/v1` | 工厂 `192.168.3.x` 直连 NAS 网关 |
| **电视默认** | `http://192.168.8.11:3065/v1` | 旁路由 8.11 `/etc/halotv-ai-fwd.sh`：`PREROUTING -i br-lan --dport 3065 DNAT → 192.168.3.222:3065` + `POSTROUTING -o ztc3q56ngy MASQUERADE`，`rc.local` 开机；电视实测 `/api/ai/test` **0.148 / 0.155 / 0.152 s** |
| 备用（公网） | `https://wb.2582580.xyz/v1` | 公网 HTTPS，电视可达、模型列表与 NAS 同一套；但实测 **0.987–1.936 s**，慢 6–12 倍；旁路由不可用时用 `TV_AI_TV_BASE` 切过去。与内网同一把 Key，切换不用改 Key |
| 不可用 | `http://192.168.192.66:3065/v1` | NAS 的 ZeroTier 地址；电视无 ZT 路由，且 APK 明文白名单只放行 `192.168.3.222` / `192.168.8.11`，直接报 `Cleartext HTTP traffic to 192.168.192.66 not permitted` |

> ⚠️ 8.11 的 DNAT 只匹配 `-i br-lan`，所以从工厂 `3.x` 的 PC `curl 192.168.8.11:3065` 会得到 502，属正常；电视通不通只认电视端 `/api/ai/test`。
>
> `tv_ai_pair.py` 当前用 `TV_HOST_MAP = {"192.168.3.222": "192.168.8.11"}` 做换算，保留端口与 `/v1` 路径。

---

## 三、答题成长报告 + 自适应调参

先说清楚：**出题仍然是电视的内置题库 + 家长自建题库，不是 LLM 现场出题**。HA 侧是规则引擎——每轮结束记一笔账，算完成率，决定下一轮的题型 / 难度 / 题量，再写回电视设置。

- 脚本 `/config/llm_agent/quiz_stats.py`：
  - `report <base64(json)>`：记录一轮（`{subject, correct, total, passed, mistakes}`）→ 决策下一轮 → `POST /api/kids/config` 写回电视（**只传 `quizSubject / quizDifficulty / quizQuestionCount / quizPassCount`，不传 `allowed`**，避免覆盖电视白名单；只改设置不打断当前结果页）→ 更新 `quiz_growth.json`；
  - `show`：给 `sensor.halotv_quiz_growth` 输出 headline / growth_text / `next_*` 等属性；
  - `import-records`：从 `records.jsonl` 回灌历史；`preview`：只算不写。
  - 数据在 `quiz_stats.jsonl`（保留 1000 条）。
- 自动化 `halotv_kids_quiz_report`（别名 `[飞书] 小小答题结果`）：
  `shell_command.halotv_quiz_report_process` → delay 2s → `homeassistant.update_entity sensor.halotv_quiz_growth` → delay 1s → `cn_im_hub.send_message` 推送「原文 + 空行 + 成长段」→ 4 个 `choose` 把 `next_*_label` 同步到 `input_select.halotv_quiz_*`（先改题型，delay 1.2s 等难度选项刷新后再选难度 / 题量 / 过关数）。
- 自适应规则：

| 触发 | 动作 |
|---|---|
| 连续 2 轮正确率 ≥95% | 轮换到练得最少 / 最久没练的题型（池 `0–6` + `11–15`，学段 ≥6 去掉幼儿题）+ 难度 +1（0–3 档）+ 题量 `5→10→15→20→30`（自动加量封顶 30） |
| 单轮 <80% | 留原题型 + 难度 -1 |
| 单轮 <60% | 题量 -1（下限 5） |
| 幼儿题 / 自建题 | 固定 `difficulty=0`（不分难度） |

- 坑：`input_select.halotv_quiz_difficulty` 的选项会随题型被改成 `[不分难度]`，此时直接 `select_option 不分难度` 会报 `Invalid option` —— 必须等 `halotv_quiz_difficulty_label` 先把选项改好（所以自动化里题型、难度之间有 1.2s 延迟）。

---

## 四、HA 仪表盘：`HaloTV · AI 接入` 面板

位置：**总览（`tv-remote`）→ 小米电视 → `HaloTV · AI 接入`**（紧跟「HaloTV 儿童答题」之后）。内容：状态摘要（状态 / 模型 / 网关 / Key 尾号 / 配对码 / 上次配对）+ `sensor.halotv_ai_access` 实体行 + 「刷新状态」按钮（`homeassistant.update_entity`）+ 折叠说明「AI 接入怎么用」。答题成长则一直在「HaloTV 儿童答题」面板正文末尾（`sensor.halotv_quiz_growth` 的 `growth_text`）。

### ⚠️ `custom:seagull-panel` 模板坑（踩过一次）

`seagull-panel` 卡片里的 `{{ }}` 是**前端 JS 表达式**，**不是 HA Jinja**！注入的只有 `states / st / attr / is_state / num / int / float / round / lookup / clock / dur / now / min / max / abs / bar / pct`：

- **不支持** `state_attr()`、`or` / `and`、`{% if %}`、Jinja 管道过滤器；
- 写错**不报错**：整段渲染成空白，或把 `{% if … %}` 原文漏在卡片上；
- 正确写法：`{{ attr('sensor.halotv_ai_access', 'model') || '—' }}`、三元 `{{ cond ? 'a' : 'b' }}`、`{{ attr('sensor.x', 'n') | int(0) }}`（JS 位或当取整）；
- `text` 块走 `miniMd`：支持 `- ` 列表、`**粗体**`、`` `code` ``、`##` 标题、`>` 引用，**不支持编号列表**；`rows` 的 `value/sub`、`buttons` 的 `show` 同引擎；
- 验证别用 `/api/template`（那是 Jinja，结果不算数）—— 按 `seagull-panel.js` 同款 `_tpl` 逻辑 + 当前 `/api/states` 离线跑一遍；
- 改 Lovelace 用 HA WebSocket `lovelace/config` + `lovelace/config/save`（`url_path: tv-remote`），改前备份 `.storage/lovelace.tv-remote`；别直接手改 `.storage`。

---

## 五、验收与备份

- 电视「AI 接入」卡片：`已接入 · 模型 baipiao · Key …4836 · http://192.168.8.11:3065/v1`，点「测试连接」出「连接正常」（约 0.15s）；
- 电视 `/api/ai/status`：`paired:true, base_url:http://192.168.8.11:3065/v1, model:baipiao, key_tail:…4836, test_ok:true, pair_active:false`；
- HA `sensor.halotv_ai_access`：`已接入 baipiao`，属性 `paired=true, base_url=http://192.168.8.11:3065/v1, last_pair_ok=true, last_error=''`；等 15s 不重复配对；
- HA `sensor.halotv_quiz_growth`：`第N轮 xx% · 累计 xx% · 下一轮 题型·难度·题量`；
- 无 PIN 调 `/api/ai/config` / `/api/ai/test` / `/api/tv/launch` 均 `kidsLocked: true`；
- 电视 `/api/state`、`/api/ai/status`、配对页 HTML、SharedPreferences 均无明文 Key（只有 `key_tail`）。

改前备份（NAS 侧）：`llm_agent/tv_ai_pair.py.bak-*`、`quiz_stats.py.bak-*`、`.storage/lovelace.tv-remote.bak-*`、`configuration.yaml.bak-20270101-*`。电视重新出码时 HA 会自动配对并写 `llm_agent/tv_ai_last.json`。

## 飞书智能体增强后（2027-01-01 晚）能直接问答题情况

- `sensor.halotv_quiz_growth`、`sensor.halotv_ai_quiz`、`sensor.halotv_ai_access`、`sensor.halotv_kids_state` 与 `input_select.halotv_{quiz_subject,quiz_difficulty,quiz_question_count,quiz_pass_count,ai_topic,ai_count}`、`script.halotv_quiz_now|halotv_quiz_exit|halotv_ai_quiz_now|halotv_ai_quiz_clear` 已暴露给 `extended_openai_conversation`；在飞书私聊直接问「孩子最近答题怎么样」「AI 出题现在什么难度」即可拿到成长摘要（轮次 / 正确率 / 薄弱项 / AI 档位），说「把 AI 出题主题改成数学」会写 `input_select.halotv_ai_topic`。
- 完整改动（提示词 4483 字、暴露实体 72→98、`max_tokens 4096`）见 [`halo-tv-kids-ha` HA-INTEGRATION.md §5](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
- **用法也能直接问智能体（v2，2027-01-01 17:49）**：提示词内置【功能说明】，飞书里问「AI 智能出题怎么使用」「和儿童答题有什么区别」「AI 出题的难度怎么升」会答面板路径（总览→小米电视→粉色卡片）、7 个主题、5/10/15/20/30 题、独立 AI 题库（200 题）、答题页标题「智能出题」、L1–L5 升降规则、清空不清档位；只发「孩子答题」只汇报成绩、不会往电视弹题（要出题说「开始答题 / 给孩子出题」或「用数学主题出 5 道 AI 题」）。

## AI 出题稳定性修复（2027-01-01 晚，136/137）

- **出题改后台 + 换主题接管**：HA `shell_command` 有硬 60 秒超时（`timeout 170` 无效），15 题这种长题量会被杀在半路（19:34 那轮「逻辑·15 题」就是这么没的：题库没上传、电视没切、锁残留）。新增 `/config/llm_agent/ai_quiz_gen_bg.sh`（`setsid python3 ai_quiz.py gen … </dev/null >>ai_quiz_gen.log 2>&1 &` 立刻返回），`configuration.yaml` 的 `shell_command.halotv_ai_quiz_gen` 改走它；`scripts.yaml` 的 `halotv_ai_quiz_now` 加 `delay: 00:00:02` 再刷传感器（脚本 `mode: single`，换主题至少隔 2 秒再点）；`ai_quiz.py` 锁里记 pid，新请求对活锁 SIGTERM→1.5s→SIGKILL 接管（实测 0.42s 杀掉旧的），`show` 见 `running=true` 但 pid 死/无锁自动改判「AI 出题中断（可重新出一轮）」。
- **主题 7→16**：`input_select.halotv_ai_topic` 增 古诗 / 科学小问号 / 认一认 / 找规律 / 数一数 / 识图 / 识水果 / 识物 / 猜谜语；`ai_quiz_levels.py` 每档 L1–L5 各补 9 个口径（识图/识水果/识物 `图中是什么东西/水果/物品？ <emoji>` 走电视 `QuizPrompt.picturePrompt` 大图；数一数 `数一数：<emoji×n>，一共有几个<名>？` 选项 `N 个`；猜谜语文字谜面；认一认/古诗/找规律/科学小问号按档位给范围与示例），79 对 emoji/名称均对照过电视 `QuizEmojiArt.ART` 与 `QuizKidTopics`；飞书提示词同步升 v3（6409 字，16 主题 + 换主题流程）。
- **飞书推送**：`cn_im_hub/providers/feishu/api.py` token 缓存 7000→5400 秒、加锁、遇 token 失效码（99991601/99991661/99991663/99991668/99991672）或提示文案清缓存重取并重试一次；19:37 漏推的 AI 报告已于 19:56:44 补发；19:58:35 孩子答完识图 5/5，19:58:41 自动化自动推送第 9 轮报告成功（100.0%（5/5）· 累计 91.0%（132/145）· AI 档位 L2→L3），修复后的真实推送链路已跑通。
- **真机验收**：19:57:50 逻辑 5 题 → 19:57:54 换识图 → 19:58:12 完成 17.9s，`sensor.halotv_ai_quiz`「AI 题库 5 题 · 识图 · L2 一年级 · 4/5 过关 · 01-01 19:58」，电视 `kids.quizSubject=16 count=5 pass=4 aiQuiz={count:5}`。
- 完整改动与备份清单见 [`halo-tv-kids-ha` HA-INTEGRATION.md §6](https://github.com/cbywyz/halo-tv-kids-ha/blob/main/HA-INTEGRATION.md)。
