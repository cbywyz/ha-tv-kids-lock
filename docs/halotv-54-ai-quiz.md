# HaloTV 5.4.8 / 5.4.9 · AI 智能出题（题型 16 + 独立 AI 题库 + 动态标题）

> 2027-01-01 加。适配 APK：`HaloTV-5.4.8-kids-ha-standard-jp.apk`（versionName 5.4.8 / versionCode 455）。
> 2027-01-02 增补：**AI 智能出题自适应难度 L1–L5**（连续答对升档、答错降档，只改 HA 侧出题提示，无需重装 APK），见第 3.1 节。
> 2027-01-01 深夜 5.4.9（`versionCode 456`）：保留答题页「家长」按钮但堵死电视端退出 / 加时、控制中心去退出入口、设置新增「修改密码」、新接口 `POST /api/kids/pin`，本机 PIN 已轮换并同步 HA，见第 7 节。
> 目标：**原来的按原来的，AI 的按 AI 的**——原「HaloTV 儿童答题」面板（内置题 0–6 + 幼儿题 11–15 + 家长自建题 7–10）一点不变；新加一块独立的「HaloTV · AI 智能出题」面板，每次点按钮让飞书智能体同款模型**现场出全新一批题**，推到电视开考。

## 1. 两套怎么区分

| | 原来的「HaloTV 儿童答题」 | 新增「HaloTV · AI 智能出题」 |
|---|---|---|
| 面板位置 | 小米电视页第 3 块（蓝） | 小米电视页第 4 块（粉，紧挨在儿童答题后面） |
| 题目来源 | 电视内置题库 + 家长自建题库（`halo_parent_questions_v1`） | 每次现场调模型网关生成，上传到**独立 AI 题库**（`halo_ai_questions_v1`，最多 200 题） |
| 题型 ID | 0–6、7–10、11–15 | **16**（`QuizOptions.AI_QUIZ`，只由 HA 触发；电视自己的题型设置里不出现，避免误选） |
| 选择器 | `input_select.halotv_quiz_subject / difficulty / question_count / pass_count`（原样保留） | `input_select.halotv_ai_topic`（综合/数学/语文/英语/常识/逻辑/科学）+ `input_select.halotv_ai_count`（5/10/15/20/30） |
| 按钮 | 立即出题（`script.halotv_quiz_now`）/ 退出答题 | AI 出题（推到电视）（`script.halotv_ai_quiz_now`）/ 清空 AI 题库（`script.halotv_ai_quiz_clear`） |
| 难度 | 内置题 跟随学段/基础/中等/挑战；幼儿/自建不分难度 | 电视端 `difficulty=0`（不分难度）；**HA 侧自适应档位 L1 启蒙 → L2 一年级 → L3 二年级 → L4 三年级 → L5 挑战**，写进出题提示词 |
| 电视页标题（5.4.8） | 综合 → `趣味答题`；具体题型 → 题型名（如 `数学`、`数一数`、`识图`、`20 以内加减`） | `智能出题` |
| 答题后 | 推飞书报告 + 计入 `quiz_stats`，连续 2 轮 ≥95% 自动换题型/升难度/加题量 | 同样推飞书报告 + 计入 `quiz_stats`，并**结算 AI 难度档位**（全对或连续 2 轮 ≥95% 升一档，<80% 降一档，其余保持；电视设置不动，保持 `quizSubject=16` 和原题量，下次出题按新档位） |
| 家长自建题库 | 自己用，不受 AI 影响 | 不动 `halo_parent_questions_v1`，AI 题也不会混进内置/自建池 |

> 注意：`quiz_stats.py` 已把 `(16, "AI 智能出题")` 加入 `SUBJECTS`；`decide()` 遇到 `cur_sub == 16` **不换题型、不写电视设置**（`changes: {}`），只按本轮成绩结算 `ai_quiz_level.json` 档位；避免自适应把电视从 AI 模式切回内置题型或改乱电视难度/题量。

## 2. 电视端（HaloTV 5.4.8）

### 新增 / 改动

- `QuizOptions.kt`：`const val AI_QUIZ = 16`；`allSubjects = subjects + (AI_QUIZ to R.string.quiz_subject_ai)`；`subject()` 放行 16；`subjectLabel()` 支持 16；`difficultiesFor()` 对 16 返回不分难度。
- `AiQuizStore.kt`（新）：`PREFS = "halo_ai_questions_v1"`，`MAX_QUESTIONS = 200`，`MAX_JSON_CHARS = 262144`。校验规则：题干 ≤56 字符非空唯一、选项 2–4 个各 ≤18 字符且互不相同、`answer` 为 0..3 的整数且等于正确选项下标、拒收控制字符；规范化存 `questions`（JSON 数组）/`updated`（ms）/`count`。`active()` 读回 `QuizQuestion(answer 单元素 Set)`。
- `QuizBank.kt`：`round(..., aiQuestions = emptyList())`；`topic == AI_QUIZ` 时池子**只**取 `aiQuestions.distinctBy { prompt }`（不混内置、不混家长题，不足也不再补内置）；原有每轮选项打乱/正确位置均摊逻辑不变。
- `ParentQuizStore.kt`（`QuizHistory.newRound`）：`subject == 16` 时把 `AiQuizStore.active(context)` 传进去；AI 题库为空时回落到内置综合（与自定义题型回落逻辑一致）。
- `HaQuizBridge.kt`：`AI_BANK = "/api/kids/ha/ai-bank"`，`saveAiBank()` / `clearAiBank()`；路径纳入 `isOurs()`（走 `parentCommand`，需要 `X-Aerial-Pin`）。
- `PhoneServer.kt`：
  - `POST /api/kids/ha/ai-bank`（表单）：`questions=<JSON 数组>` 整批替换 AI 题库；或 `clear=1` 清空。返回 `{..., "saved": true/false, "aiBank": {saved,count,updated|error}}`。
  - `GET /api/state`：`kids.aiQuiz = {count, updated}`；`kids.quizSubjects` 改为 `QuizOptions.allSubjects`（多一行 `[16, "AI 智能出题"]`）。
  - `kidsConfig()` 校验改用 `allSubjects.none { ... }`，所以 `POST /api/kids/config` 可以把 `quizSubject` 设为 16。
- `halo.js`：`QUIZ_CUSTOM_SUBJECTS = [7, 8, 9, 10, 16]`，手机页选择 16 时难度显示「不分难度」。
- **答题页标题跟随当前题型（5.4.8 新增）**：`QuizPanel.render()` 里标题不再是写死的 `R.string.quiz_title`，而是按本轮 topic（`QuizOptions.subject(Restricted.quizSubject, QuizOptions.stage(Restricted.quizStage))`）选择：
  - `16`（AI）→ 新增字符串 `quiz_title_ai`：中文 **智能出题** / 英文 `Smart quiz`；
  - `0`（综合）→ 原 `quiz_title`：**趣味答题** / `Quiz time`；
  - 其它具体题型 → `QuizOptions.subjectLabel(topic)`，即 **数学 / 英语 / 古诗 / 认一认 / 找规律 / 科学小问号 / 识图 / 识水果 / 识物 / 数一数 / 猜谜语 / 大班第一学期（全套）/ 20 以内加减 / 声母认读 / 简单偏旁部首**。
  - 标题宽 334、字号 32 自动缩到最小 17（`fitText`），长题型名不会溢出。
- `app/build.gradle.kts`：`versionCode 455` / `versionName "5.4.8"`。

### 接口速查（均需 `X-Aerial-Pin: 0000`）

```bash
BASE=http://192.168.8.103:8790/d45w74hz

# 1) 上传一批 AI 题（整批替换独立 AI 题库；answer 是正确选项下标 0..3）
curl -s -X POST -H "X-Aerial-Pin: 0000" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode 'questions=[{"prompt":"4 + 4 等于几？","options":["8","7","9","10"],"answer":0}]' \
  $BASE/api/kids/ha/ai-bank

# 2) 以题型 16 开考（电视会套 Restricted.chooseQuizSubject 校验）
curl -s -X POST -H "X-Aerial-Pin: 0000" \
  -d 'subject=16&questionCount=5&passCount=4&difficulty=0' \
  $BASE/api/kids/ha/quiz

# 3) 清空 AI 题库
curl -s -X POST -H "X-Aerial-Pin: 0000" -d 'clear=1' $BASE/api/kids/ha/ai-bank

# 4) 回读
curl -s $BASE/api/state   # kids.aiQuiz = {count, updated}; kids.quizSubjects 含 [16, "AI 智能出题"]
```

说明：电视端 `QuizBank.shuffle()` 会对每道题再打乱选项并重新计算正确下标（并在整轮里均摊正确选项位置），所以上传时的选项顺序/正确位置不要求固定。

## 3. HA 侧

### 文件

`/config/llm_agent/ai_quiz.py`（纯标准库，随 `ha-tv-kids-ha` 的 `HA-INTEGRATION.md` 提供）：

| 子命令 | 作用 |
|---|---|
| `show`（默认） | 输出一行 JSON 状态：`headline / ok / running / count / topic / pass_count / model / seconds / updated / error / level / level_label / level_name / level_pinned / level_mode / level_reason`（档位每次从 `ai_quiz_level.json` 现读，清空题库也不会丢档位；`ok && count && !running` 时 headline 按当前档位现算，不会停在出题时的旧档位；若状态卡在 `running` 且锁文件超过 `AI_QUIZ_LOCK_SECONDS`（默认 180s）自动标成「AI 出题中断（可重新出一轮）」） |
| `gen <count> <topic_b64> [pass_count] [level]` | 互斥锁（`ai_quiz_state.lock`，防连点）→ 从 `tv_ai_pair.llm_creds()` 取网关地址 / Key / 模型 → **按当前自适应档位（或第 5 个参数强制指定 1–5）**调 `/chat/completions` 出题（最多 3 次补题；题量 ≤5 要求全出，>5 至少出 60% 且 ≥5）→ 校验 + 选项重排 → `POST /api/kids/ha/ai-bank` 上传 → `POST /api/kids/ha/quiz` `subject=16&questionCount=N&passCount=round(0.8N)&difficulty=0&autoRead=<沿用电视当前 quizAutoRead>` → 写状态（headline 带 `Lx 档名`）并打印 |
| `draft <count> <topic_b64> [pass] [level]` | 只生成并打印题目 JSON（带 `level / level_label`），不碰电视（调试用；第 5 个参数可指定档位） |
| `level [set N\|"L2 一年级"\|up\|down\|auto]` | 查看当前档位（含 `pinned / mode / updated / reason`）；`set/up/down` **手动锁定**（`pinned=true, source="manual"`），`auto` 保留当前档位并切回自动（`pinned=false, source="manual-auto"`）；`set` 支持 1–5 或带档名（`L4 三年级` / `启蒙`…`挑战`） |
| `clear` | `POST /api/kids/ha/ai-bank clear=1` 清空电视 AI 题库并把状态改成「AI 题库已清空（下次出题会重新生成）」；**不清档位** |

- 共享模块 `ai_quiz_levels.py`（同目录）：档位表 `AI_LEVELS`（L1–L5 的名称 / 学段 / 老师角色 / 7 个主题的出题范围）、规则 `evaluate()` / `replay()`、档位文件读写；`ai_quiz.py` 与 `quiz_stats.py` 都 import 它。档位存 `ai_quiz_level.json`（可用 `AI_QUIZ_LEVEL_FILE` 覆盖路径，或跟随 `AI_QUIZ_STATE_DIR` / `QUIZ_STATS_DIR`）。
- 主题：`综合 / 数学 / 语文 / 英语 / 常识 / 逻辑 / 科学`（`AI_LEVELS[level].topics` 里**每个档位各带一份学段提示**，例如数学：L1 10 以内加减 → L2 20 以内加减 → L3 表内乘除 / 两步应用 → L4 万以内 / 分数初步 / 周长面积 → L5 四则混合 / 鸡兔同笼 / 周期与几何；也支持任意 ≤80 字自定义主题，按当前档位难度出题）。
- 出题提示约束：先写「难度档位：Lx 档名（学段），请严格按这个档位出题，不要超出也不要低于」+ 档位对应的老师角色；其余硬约束不变（4 选项单正确、题干 ≤40 汉字（56 字符）、选项 ≤12 汉字（18 字符）、单行无 emoji/引号/LaTeX、不要「以上都对/都不对」、去重、答案位置均匀、答案唯一无争议）；返回 `[{"prompt","options":[...],"answer":"正确选项原文"}]`（2027-01-02 凌晨起 `answer` 为正确选项原文，逐字复制 options 中正确项、不要 A/B/C/D 或数字下标；`normalize()` 用 `resolve_answer()` 逐字匹配选项，见 §3.4）。
- 环境变量：`AI_QUIZ_STATE_DIR`（状态/锁目录，默认脚本目录）、`TV_AI_BASE`（默认 `http://192.168.8.103:8790/d45w74hz`）、`TV_AI_PIN`（默认 0000）、`AI_QUIZ_STORAGE`（非容器路径跑时传 `core.config_entries` 路径）、`AI_QUIZ_TIMEOUT`（默认 120s）、`AI_QUIZ_LEVEL_FILE`（档位文件，默认同目录 `ai_quiz_level.json`）。
- 依赖 `tv_ai_pair.llm_creds()`：用的就是「HaloTV · AI 接入」里配好的飞书智能体网关（`http://192.168.8.11:3065/v1`，电视经旁路由转发；公网 `https://wb.2582580.xyz/v1` 由 `TV_AI_TV_BASE` 切换），**不用单独配 Key**。

### 3.1 自适应难度档位（2027-01-02 加）

> 电视端题型 16 不分难度（`difficultiesFor(16)` 只有 0），所以难度在 HA 侧做成**档位**，写进给模型的提示词；**不用改 APK、不用重装电视**。

| 档位 | 名称 | 学段 | 出题口径（摘要） |
|---|---|---|---|
| L1 | 启蒙 | 幼儿园大班 | 10 以内加减、认数比大小、常见字 / 拼音、最常见单词、生活常识、简单找规律 |
| L2 | 一年级 | 小学一年级 | 20 以内加减（含进退位）、100 以内整十加减、拼音拼读 / 字词、一年级单词、安全常识、数列图形规律 |
| L3 | 二年级 | 小学二年级 | 100 以内连加连减、表内乘除、有余数除法、两步简单应用、钟表人民币、多音字 / 成语 / 古诗名句、简单推理 |
| L4 | 三年级 | 小学三年级 | 万以内加减、多位数乘除一位数、分数小数初步、周长面积、两步以上应用、修辞 / 阅读理解、真假话 |
| L5 | 挑战 | 小学中高年级 | 四则混合、和差倍 / 鸡兔同笼、周期 / 植树、几何与单位换算、修辞病句 / 文学常识、逻辑推理、理化常识 |

**升降规则**（每轮「AI 智能出题」答完，`quiz_stats.py report` 结算一次；与原来自适应同一套阈值 `HIGH=0.95 / LOW=0.80`）：

| 本轮成绩 | 结果 |
|---|---|
| 本轮全对（如 5/5、10/10） | **升一档**（L5 封顶，提示「已是最高档」） |
| 正确率 ≥95% 且连续 2 轮（如 19/20、19/20） | **升一档**（L5 封顶） |
| 正确率 <80% | **降一档**（L1 保底，提示「继续打基础」） |
| 80%–94%，或仅单轮 ≥95% 未满 | 保持当前档位（提示「保持 Lx 巩固」） |
| 空轮（total ≤ 0） | 不动 |

- 该轮只调整档位，**不换题型、不改电视难度/题量/过关数**（`changes: {}`，电视 `quizSubject` 保持 16）。例如 5 题一轮：5✅ 升档、4✅（80%）保持、≤3 降档。
- 首次上线没有 `ai_quiz_level.json` 时，`quiz_stats.py` 会用更早的 AI 记录回放补算；也可手动 `python3 quiz_stats.py level-sync` 从 `quiz_stats.jsonl` 全部 AI 轮回放并落盘。
- 档位落盘在 `/config/llm_agent/ai_quiz_level.json`：`{"level":2,"updated":"...","reason":"AI 连续答对（本轮 5/5 全对）→ 难度升一档：L1 启蒙 → L2 一年级","source":"quiz_stats"}`。
- 展示位置：① `sensor.halotv_ai_quiz` 新增属性 `level / level_label / level_name`；② 粉色面板「HaloTV · AI 智能出题」第二行「**当前难度**：L2 一年级（连续答对升档 · 正确率 <80% 降档 · 下次「AI 出题」按此档出题）」+ 折叠说明加「难度自适应」；③ `ai_quiz.py gen` headline 带档位，如「AI 题库 5 题 · 综合 · L2 一年级 · 4/5 过关 · 01-01 17:10」；④ 飞书答题成长段：`🧭 AI 难度档位：L2 一年级（本轮升档）` + `🎯 下一轮：AI 智能出题 · L2 一年级 · 5 题` + `调整：AI 连续答对（本轮 5/5 全对）→ 难度升一档：L1 启蒙 → L2 一年级`；`quiz_growth.json` 增 `ai_level / ai_level_label / ai_level_action`。
- 自动化 `halotv_kids_quiz_report` 小改一处（2027-01-02）：同步题型那个 `choose` 的条件加上 `in input_select.halotv_quiz_subject.options` 成员校验（原来只判非空/不等），否则 AI 轮 `next_subject_label=AI 智能出题` 不在下拉选项里会让 `input_select.select_option` 报错、中断后面的同步块。
- 手动兜底：`python3 ai_quiz.py level` 查看；`python3 ai_quiz.py level set 2` 手动锁定 L2；`python3 ai_quiz.py level down|up|auto` 降/升一档或恢复自动；`python3 quiz_stats.py level-sync` 按历史重算（手动锁定时跳过）。

### 3.2 手动锁定档位 + 自定义题目要求 + 飞书调档（2027-01-01 深夜，用户 139）

> 用户此前只能靠答错降档、题越出越难，且总出同几类题；飞书智能体还回「无法手动调档」。根因：`ai_quiz.py level set` 后端早就有，但没暴露成 HA 脚本 / 面板控件 / 飞书工具，`decide()` 也没有「锁定」概念。

**手动锁定 `pinned`**

- `ai_quiz_level.json` 增 `"pinned": bool`；`ai_quiz_levels.py` 增 `is_pinned()` / `level_mode()`（`manual` / `auto`）/ `save_level(level, reason, source, pinned=False)`。
- `ai_quiz.py level set|up|down` → `pinned=true, source=manual`；`level auto` → 保留当前档位、`pinned=false, source=manual-auto`。
- `quiz_stats.py decide()`：AI 轮且 `pinned` → 强制 `hold`（`after=before`，返回 `ai_level_pinned=True`，reason「AI 难度手动锁定 Lx（本轮成绩不自动调档…）」），`growth_text` 写「🧭 AI 难度档位：Lx（手动锁定，本轮成绩不调档）」；`do_level_sync` 跳过；`do_report` 只在档位真的变化时落盘（自动改档会清 `pinned`）。**未锁定时升降规则不变。**
- `sensor.halotv_ai_quiz` 属性增 `level_pinned / level_mode / level_reason`，headline 按当前档位现算。

**自定义题目要求**

- `input_text.halotv_ai_custom_topic`（≤80 字，initial 空）；`script.halotv_ai_quiz_now` 增可选字段 `level`（出题前先设档），`topic_final` 优先级：传参 `topic` > 自定义要求（非空/unknown）> `input_select.halotv_ai_topic`。自定义文本直接进 `expand_topic`（`"%s（按 %s · %s 难度出题）"`），可写「20以内加减法」「只出《咏鹅》古诗」「数一数 1–10」。

**HA 实体 / 脚本**

- `input_select.halotv_ai_level`：自动（跟答题表现）/ L1 启蒙 / L2 一年级 / L3 二年级 / L4 三年级 / L5 挑战。
- `shell_command.halotv_ai_level_set`（参数 `level | string`）/ `_auto` / `_up` / `_down`。
- 脚本（已暴露给飞书）：`halotv_ai_quiz_level_set`（`[电视] 设置 AI 出题难度档位`，支持 1–5、`L2 一年级`、`up/down/auto/自动`，做完同步下拉）、`halotv_ai_quiz_level_apply`（应用面板下拉）、`halotv_ai_quiz_level_down`（降一档并锁定）、`halotv_ai_quiz_custom_clear`（清空自定义）。
- 自动化 `halotv_ai_level_sync_select`（alias `[电视] AI 难度下拉跟随当前档位`，实体 ID `automation.dian_shi_ai_nan_du_xia_la_gen_sui_dang_qian_dang_wei`）：HA 启动 / `sensor.halotv_ai_quiz` 变化时把下拉同步为当前锁定档位或「自动」，修重启后 `input_select` 回 `initial` 与真实档位不一致。
- 坑：脚本变量里 `level` 可能是 int（REST 传数字），不能直接 `'自动' in level`（`TypeError: argument of type 'int' is not a container or iterable`）——先 `(level | default('', true) | string) | trim | lower`；`halotv_ai_quiz_now` 的 `level` 字段通过 `lv | string` 传。

**面板（`tv-remote` 粉色卡片）**

- rows：`input_select.halotv_ai_level`（选好点应用）、`input_select.halotv_ai_topic`、`input_select.halotv_ai_count`、`input_text.halotv_ai_custom_topic`（自定义题目要求（可选，优先））。
- 按钮：`应用难度` → `halotv_ai_quiz_level_apply`、`降一档` → `halotv_ai_quiz_level_down`、`清空自定义` → `halotv_ai_quiz_custom_clear`；帮助折叠加「手动调档」「指定题目」。未改 `seagull-panel.js`，无需升 `?v=`；客户端刷新页面一次即可。

**飞书智能体（提示词 v4b，8137 字 md5 `0ac90f06958a4a7bcc216636b5af55f8`）**

- 说「把 AI 难度降到 L2 / 降一档 / 升一档 / 恢复自动调档」→ `script.halotv_ai_quiz_level_set`；说「用 L2、数一数主题出 5 道 AI 题」「出 5 道 20 以内加减法」→ `script.halotv_ai_quiz_now`（`topic` / `count` / `level`）。
- **坑**：该 custom 组件 `execute_service_single()` 强制要求 `service_data` 带 `entity_id`/`area_id`/`device_id`（且必须是已暴露实体），否则报 `One of 'entity_id', 'area_id', or 'device_id' is required`——所有脚本调用示例必须写 `"entity_id":["script.xxx"]`。新暴露 6 个实体（`input_select.halotv_ai_level`、`input_text.halotv_ai_custom_topic`、4 个脚本）。
- 实测：飞书「把 AI 出题难度降到 L2」9.3s 成功（`pinned=true`、下拉 `L2 一年级`）；「恢复到自动调档」17.8s 成功（`mode=auto`、下拉「自动（跟答题表现）」）；「把 AI 自定义题目要求设成 20 以内加减法」5.9s 成功写入（测后清空）。最终档位已设 **L2 一年级（手动锁定）**。

**验收（纯 HA 侧，离线 + 真实网关 draft，未碰电视）**

- `tmp/halotv_ai/fix139/test_139_offline.py` 隔离单测 `ALL_OK`：set/down/up/auto/clamp、`show` 对旧 headline 按当前档重算、`build_prompt` L2、pinned 轮 `decide()` hold + `ai_level_pinned` + growth_text「手动锁定」、unpinned 全对仍升档。
- 真网关 `draft 3 ... 2 2`（20以内加减法 L2）出 `12-7=？/6+5=？/9+8=？` 全过校验。
- REST：`level_set {"level":2}` → L2 pinned；`level_down` → L1；`select_option L4 三年级` + `level_apply` → L4；`auto` → 自动；`set "L3 二年级"` → L3；带 `entity_id` 调 `{"level":1}` 也 200；`check_config valid` + 两次重启（541 states）；用户在手机面板 21:27 实际改数量/主题并点 AI 出题成功，21:28:18 完成 10 题找规律。

### 3.3 识图 / 识水果 / 识物 / 数一数 正确答案机械校验（2027-01-01 深夜，用户 140）

- 家长反馈 22:08 那轮 L1「识图」里选了「帽子」被判错；真网关复测 3 轮 `draft 10 识图 L1` 复现：`图中是什么东西？ 🥕` 选项 `[胡萝卜, 黄瓜, 土豆, 玉米]`，模型给的 `answer=2` 指向「土豆」。原因是 `normalize()` 以前直接信任模型给的 `answer` 下标。
- 修：`ai_quiz_levels.expected_choice(topic, prompt)` 按白名单算正确选项——识图/识物用 `_PIC_PAIRS`、识水果用 `_FRUIT_PAIRS` 按题干末尾 emoji 查中文名（去掉 U+FE0F 再比，`✏`/`✏️` 都认）；数一数按重复 emoji 个数算 `N 个`。`ai_quiz.normalize(rows, seen, topic)` 对 `VERIFIABLE_TOPICS`（识图/识水果/识物/数一数）不再看模型 `answer`：正确项在选项里就强制改下标，算不出 / 缺失就丢弃整题让 `generate()` 补题。其它主题原逻辑不变。
- 每轮校验后的题目落盘 `ai_quiz_last_questions.json`，方便以后核对家长反馈。
- 验收：离线 `test_140_offline.py` 全过（🧢→帽子、🥕→胡萝卜、🍉→西瓜、数一数 4 个、✏/✏️、未知 emoji / 选项缺失丢弃、数学题原规则不变）；真网关 `draft 10 识图 L1` 10/10 全对。脚本由 `command_line` 轮询直接调用，覆盖文件即生效，无需重启 HA。

### 3.4 非受检主题改「答案原文」匹配（2027-01-02 凌晨，用户 149）

- 用户反馈「AI 智能出题出的题目，下面所有答案都是错的，明明选了正确的也判错」。查电视 `/api/state`（`quizSubject=16`、`aiQuiz={count:10, updated:1798820411977}`）与 NAS `llm_agent/ai_quiz_last_questions.json`：00:20 生成的「常识」L1 10 题里 **6 题**模型给的 `answer` 下标指错——过马路要看什么（`[云朵,红绿灯,书包,小皮球]` `answer=2`→书包，应红绿灯）、蜜蜂喜欢采什么（→石头，应花蜜）、用什么闻气味（`[耳朵,嘴巴,鼻子,眼睛]` `answer=0`→耳朵，应鼻子）、中秋节常吃什么（→汤圆，应月饼）、饭前先做什么（→画画，应洗手）、爱护图书怎样（→撕掉书页，应轻轻翻看）；`quiz_stats.jsonl` 00:23:02 那轮 `correct=6 total=10 passed=false`、`quiz_growth.json` 第 17 轮 60%，与孩子反馈吻合。根因：3.3 的 `expected_choice()` 机械校验只覆盖 `VERIFIABLE_TOPICS = ("识图","识水果","识物","数一数")`，其它主题仍走旧 `parse_answer()` 直接信任模型整数下标。
- 修（`llm_agent/ai_quiz.py`）：① `build_prompt()` 输出格式改为 `[{"prompt":"题干","options":[...],"answer":"正确选项原文"}]`，明确「`answer` 必须逐字复制 `options` 中正确选项的原文（如正确选项是「2」就写 `"answer":"2"`），不要写 A/B/C/D 或数字下标」；② 删 `parse_answer()`，新增 `resolve_answer(value, choices)`——只接受字符串，`clean_text(…, 18)` 后精确匹配选项，不中再做 `casefold()` 忽略大小写唯一匹配，数字 / 字母 / 匹配不上返回 `None`；③ `normalize()` 非受检主题改用 `resolve_answer()`，失败整题丢弃由 `generate()` 补题（≤5 题全出齐、>5 题至少 `max(5, ceil(0.6n))`、最多 3 轮）；选项重排后仍写 `answer=choices.index(correct)`，电视端 `AiQuizStore` 协议不变；受检 4 主题仍走 `expected_choice()`。
- 验收：离线单测 `tmp/halotv_ai/quiz_fix_test/` T1–T6 全过（原文答案重排、数字/字母/不匹配/缺 answer 均丢弃、受检主题忽略错答案、casefold 唯一匹配、00:20 旧批转原文后 10/10、提示含原文要求）→ `ALL AI_QUIZ FIX TESTS PASSED`；NAS `/tmp/ai_quiz_fix_test` 真网关 `draft 10 5bi46K+G 8 1`（常识 L1）10/10 正确、`draft 5 56eR5a2m5bCP6Zeu5Y+3 4 2`（科学小问号 L2）5/5 正确；部署前另测 常识 L1 / 科学小问号 L2 / 猜谜语 L1 / 找规律 L2 小样本均输出选项原文且正确。
- 部署：NAS `ai_quiz.py` 备份 `ai_quiz.py.bak-answertext-20270102-010201` 后覆盖（26,337 B，SHA256 `3920e70f061f6a2d38d7dd0952ff8dfced0e7c9e7a79e9223a2088ad1a25d41d`，`py_compile` OK，删 `__pycache__`）；每 5 秒被 `command_line` 调用，覆盖即生效，无需重启 HA。
- 电视题库已换新：用已校验的 10 题「常识」L1 经 `POST /api/kids/ha/ai-bank` 整批替换（`saved=true, count=10, updated=1798822928277`，`/api/state.kids.aiQuiz={count:10, updated:1798822928277}`）；NAS 旧 `ai_quiz_last_questions.json` 备份为 `ai_quiz_last_questions.bad-answer-20270102-0020.json`，新 10 题写入 `ai_quiz_last_questions.json`（1,233 B）。`sensor.halotv_ai_quiz` headline 仍显示旧「… 01-02 00:20」直到下次 `gen`；若电视当时停在旧答题页需退出重进 / 重新出一轮才用新题；替换时电视 Kids 会话活跃（正在使用），未动 adb、未熄屏。

### `configuration.yaml` / `scripts.yaml` / 面板

完整可粘贴片段见 `halotv-54-example.yaml`，要点：

- `command_line` 加 `sensor.halotv_ai_quiz`（`/usr/local/bin/python3 /config/llm_agent/ai_quiz.py show`，`scan_interval: 5`，`json_attributes` 列全 13 个字段，含 `level / level_label / level_name`）。
- `input_select` 加 `halotv_ai_topic`、`halotv_ai_count`（与原来 `halotv_quiz_*` 分开）。
- `shell_command` 加 `halotv_ai_quiz_gen`（`timeout 170 ... ai_quiz.py gen "{{ count | default(5) }}" "{{ topic | default('') | base64_encode }}"`）和 `halotv_ai_quiz_clear`。
- `scripts.yaml` 加 `halotv_ai_quiz_now`（把面板选的主题/数量传给 shell_command，完成后刷新 `sensor.halotv_ai_quiz` / 儿童状态实体）和 `halotv_ai_quiz_clear`。
- `customize` 加 `sensor.halotv_ai_quiz: friendly_name: "儿童电视桌面·AI 智能出题"`。
- Lovelace「小米电视」视图（`url_path: tv-remote`）面板 **`HaloTV · AI 智能出题`**（`tone: pink`，`span: 2`，插在「HaloTV 儿童答题」后面）：状态文字（JS 模板 `attr(...) || ...`，不能用 Jinja 的 `state_attr`）、**「当前难度」行**（`attr('sensor.halotv_ai_quiz','level_label') || 'L1 启蒙'`）、主题/数量两行选择器、按钮「AI 出题（推到电视）」「清空 AI 题库」、状态行、折叠说明（2027-01-02 加「难度自适应」条目）。
- `quiz_stats.py`（2027-01-02 起）：`SUBJECTS` 含 `(16, "AI 智能出题")`；`decide()` 对 16 走 AI 分支——结算档位（`ai_level_before/after/label/action/reason`），`next_difficulty_label` 填 `Lx 档名`，`changes: {}`，`reasons` 写升降档原因；`do_report` 把新档位写进 `ai_quiz_level.json`（`preview` 不写）。

## 4. 怎么用

1. 打开 HA → 总览（tv-remote）→ 小米电视 → **「HaloTV · AI 智能出题」**（粉色那块，在「HaloTV 儿童答题」下面）。
2. 选主题（如 数学 / 综合）和数量（5–30 题）→ 点 **「AI 出题（推到电视）」**。
3. 等待约 10–30 秒（面板第一行显示「正在出题…（数学 · 5 题 · L2 一年级）」，`sensor.halotv_ai_quiz` 每 5 秒轮询）。成功后电视自动解锁并弹出 AI 题，标题显示 **智能出题**，按面板上的**当前难度档位**出题。
4. 答完/退出后照常推飞书答题报告、计入答题成长；报告里多一行 `🧭 AI 难度档位：Lx …（本轮升档/降档/保持）`——全对升一档、<80% 降一档，其余保持；下次点「AI 出题」就按新档位出题（题型/题量/过关数不变）。
5. 再点一次会**重新生成一批并覆盖**上一批 AI 题；「清空 AI 题库」只清 AI 题（不清档位）。想用原来的题库，直接用「HaloTV 儿童答题」面板（立即出题），两边互不影响。
6. 电视页标题变化：出「数一数」显示 **数一数**、「识图」显示 **识图**、数学显示 **数学**……综合仍显示 **趣味答题**；AI 显示 **智能出题**。
7. 手动调档：面板「AI 难度档位」下拉选 L1–L5 → 点「应用难度」= 手动锁定（成绩不再自动升降）；点「降一档」直接降一档并锁定；选「自动（跟答题表现）」→「应用难度」恢复自动。飞书里可直接说「把 AI 难度降到 L2 / 降一档 / 恢复自动调档」。CLI 兜底：`python3 /config/llm_agent/ai_quiz.py level set 2 | up | down | auto`。
8. 指定弹出什么题：在「自定义题目要求」输入最多 80 字（如「20以内加减法」「只出《咏鹅》古诗」），出题时**优先于 16 主题下拉**；点「清空自定义」回到下拉主题。飞书可说「用 L2、数一数主题出 5 道 AI 题」或「出 5 道 20 以内加减法」。

## 5. 验收记录（2027-01-01，真机小米电视）

- 安装 `HaloTV-5.4.8-kids-ha-standard-jp.apk`（7,370,549 字节，SHA256 `eb6741ea2ece623fa63775cce1b31a25242b5ba6fed3238ff61f4e92503c619a`，签名 `626bc0b3…` 校验通过；覆盖电视上已装的 5.4.7 / `versionCode 454`）：`dumpsys package` 显示 `versionCode=455 versionName=5.4.8`；原题库 / 白名单（`allowed` 4 项）/ 出题设置（`subject=14 count=50 pass=30 autoRead=True`）原样保留。
- `/api/state`：`kids.quizSubjects` 17 项含 `[16,"AI 智能出题"]`；`kids.aiQuiz={count:0,updated:0}`。
- 真实网关（`baipiao`）出题：`gen 5 数学` 出 5 道数学题并推电视成功（19.0s / 25.4s 两轮）；电视弹出「下面哪个数最大 / 18 19 11 17」等题。
- 用已知答案题库（5 道算术，全对）走完 `subject=16` 一轮：结算页「答题通过！答对 5 / 5 题」，`quiz_stats.jsonl` 新增 `{"subject":"AI 智能出题","subject_id":16,"correct":5,"total":5,"passed":true,...}`；`sensor.halotv_quiz_growth` 第 7 轮 growth_text 含「AI 智能出题 ★★★★★ 100.0%」、下一轮「AI 智能出题 · 不分难度 · 5 题」、调整原因「AI 智能出题每轮现场出新题，不自动调整下一轮设置」；电视 `quizSubject` 保持 16 未被切走。
- `ai_quiz.py` 开考时沿用电视当前 `quizAutoRead`（修复了初版写死 `autoRead=0` 会偷偷关掉自动朗读的问题）；清空 AI 题库后状态回到「还没出过 AI 题」。
- **5.4.8 动态标题实测**（小米电视，装机后依次触发 + `screencap` 核对）：`subject=14` → 标题「数一数」；`subject=11` →「识图」；`subject=0` →「趣味答题」；`subject=16`（上传受控 3 题 AI 题库 `1+1 / 2+2 / 3+3`）→「智能出题」，题面取自 AI 题库且选项乱序（`2 + 2 等于几？` 选项按 5/3/4 排列）；`subject=7` →「大班第一学期（全套）」（AutoSize 自动缩排，未溢出）。截图留在本机 `tmp/halotv_ai/shot_548_{counting,pictures,all,ai,bigclass}.png`。
- 测试后恢复电视 kids 配置（`quizSubject=14 / quizQuestionCount=50 / quizPassCount=30 / quizDifficulty=0 / quizAutoRead=True`）并清空 AI 题库（`kids.aiQuiz={count:0,updated:0}`）；与测试前快照逐键 diff 仅剩 `halo.version 5.4.7→5.4.8` 及内存余量、天气温度、桌面 stamp 等波动项，`kids` 全键一致。

### 5.1 自适应难度验收（2027-01-02，纯 HA 侧，未碰电视）

- **规则离线单测**（临时目录，`AI_QUIZ_LEVEL_FILE` / `QUIZ_STATS_DIR` / `AI_QUIZ_STATE_DIR` 隔离，假 TV 地址 `127.0.0.1:1`）：`[5/5]`→L2；连续满分→L3/L4/L5 封顶（L5 再满分保持「已是最高档」）；L3 轮 2/5→L2；L1 轮 2/5→保底 L1；4/5（80%）=保持；9/10（90%）=保持；单轮 19/20（95%，前面非连续）不加，连续两轮 ≥95% 升一档；空轮 0/0 不动；非 AI 轮（数一数）逻辑完全不变。`report` 输出 `ai_level: L2 一年级, ai_action: up`，`quiz_growth.json` 增 `ai_level/ai_level_label/ai_level_action`，`growth_text` 出现「🧭 AI 难度档位：L2 一年级（本轮升档）」与「调整：AI 连续答对（本轮 5/5 全对）→ 难度升一档：L1 启蒙 → L2 一年级」，headline 变「下一轮 AI 智能出题·L2 一年级·5题」。
- **历史补算**：`quiz_stats.jsonl` 里 2027-01-01 15:49 那轮真实 AI 成绩 5/5 被回放 → `python3 quiz_stats.py level-sync` 落盘 `ai_quiz_level.json = {"level":2,"reason":"replay 1 AI rounds","source":"level-sync"}`，即**下次 AI 出题直接用 L2 一年级**。
- **真实网关 draft（不碰电视）**：`draft 4 综合 0 2` → L2 题目「比7多5的数是？」「大的反义词是？」「apple的意思是？」「太阳从哪边升起？」；`draft 4 综合 0 5` → L5 题目「鸡兔共20只，脚共56只，兔有几只」「不求甚解常用来形容什么」「Tom did not ___ football yesterday」「冰饮料外壁的水珠主要来自哪里」，全部过校验；`build_prompt` 五档首行/主题提示各不相同（L1 10 以内 → L5 四则混合 / 鸡兔同笼）。
- **部署回读**：NAS `llm_agent/` 新增 `ai_quiz_levels.py`（13,455 字节）、更新 `ai_quiz.py`（19,624）、`quiz_stats.py`（26,841），`py_compile` 通过；`configuration.yaml` 的 `sensor.halotv_ai_quiz.json_attributes` 加 `level / level_label / level_name`；`automations.yaml` 的 `halotv_kids_quiz_report` 同步题型 `choose` 条件加 `in options` 成员校验；`check_config` → `valid`，`reload_all` 后 `sensor.halotv_ai_quiz` 属性含 `level: 2, level_label: "L2 一年级", level_name: "一年级"`（状态仍「还没出过 AI 题」）；Lovelace 面板文本回读含「**当前难度**：…」与折叠说明「**难度自适应**」；电视配置/题库本轮**未改动**（只跑了 `draft`）。

## 6. 备份与回滚

- NAS 配置备份：`configuration.yaml.bak-aiq-<ts>`、`scripts.yaml.bak-aiq-<ts>`、`llm_agent/quiz_stats.py.bak-aiq-<ts>`、`llm_agent/ai_quiz.py.bak-aiq-<ts>`、`.storage/lovelace.tv-remote.bak-aiq-<ts>`。
- 自适应难度（2027-01-02）备份：`configuration.yaml.bak-aiadapt-20270101-170112`、`automations.yaml.bak-aiadapt-20270101-170112`、`llm_agent/ai_quiz.py.bak-aiadapt-20270101-1700`、`llm_agent/quiz_stats.py.bak-aiadapt-20270101-1700`；Lovelace 改前快照 `tmp/halotv_ai/cfg547/lovelace_pre_aiadapt.json`（改后 `lovelace_after_aiadapt.json`）。
  - 回滚脚本改动：把两个 `.bak-aiadapt-20270101-1700` 覆盖回 `ai_quiz.py` / `quiz_stats.py`，删掉 `ai_quiz_levels.py` 与 `ai_quiz_level.json`（旧版脚本不读它们），`check_config` + `reload_all`。
  - 回滚档位：`python3 ai_quiz.py level set 1` 或删 `ai_quiz_level.json`（下次 report 不存在会自动重算，彻底回旧行为需同时回滚脚本）。
- 回滚 APK：`adb install -r HaloTV-5.4.6-installed-before-547.apk`（电视现装 5.4.6 的原样备份，MD5 与 release 5.4.6 一致）；5.4.7/5.4.8 只是新增 16 号题型和 AI prefs，回滚不会动 `halo_parent_questions_v1`。
- HA 回滚：把上述 `.bak-aiq-<ts>` 覆盖回去并 `homeassistant.reload_all`，Lovelace 面板可从 `.bak-aiq-<ts>` 恢复。
- 改 HA 配置前可先 `POST /api/config/core/check_config` 校验；Lovelace 不要手改 `.storage`，用 WebSocket `lovelace/config/save`。
- 140 答案校验（2027-01-01 深夜）备份：`llm_agent/ai_quiz.py.bak-aiq140-20270101-2215`、`llm_agent/ai_quiz_levels.py.bak-aiq140-20270101-2215`；回滚直接覆盖回去（旧版忽略 `expected_choice` 校验，其它行为不变）。
- 149 答案原文校验（2027-01-02 凌晨）备份：`llm_agent/ai_quiz.py.bak-answertext-20270102-010201`、`llm_agent/ai_quiz_last_questions.bad-answer-20270102-0020.json`（00:20 旧错题库）；回滚覆盖回旧脚本并重新出一轮题即可（旧脚本只认模型数字下标，勿与新提示混用），电视端用旧脚本重新 `gen` 覆盖题库。
- 5.4.9 退出收口 + PIN 轮换（2027-01-01 深夜）备份：NAS `configuration.yaml.bak-pin549-20270101-225314`、`llm_agent/ai_quiz.py.bak-pin549-20270101-225314`、`llm_agent/quiz_stats.py.bak-pin549-20270101-225314`（回滚旧 PIN：三处一起覆盖回并重启 HA）；APK 回滚 `adb install -r` 5.4.8 版即可（PIN 存在电视 `AerialSettings` 里，回滚 APK 不会恢复旧 PIN，需用设置「修改密码」或 `/api/kids/pin` 改）。
- 139 手动锁定 + 自定义题目（2027-01-01 深夜）备份：`llm_agent/{ai_quiz.py,ai_quiz_levels.py,quiz_stats.py,ai_quiz_level.json}.bak-aiq139-20270101-211730`、`configuration.yaml.bak-aiq139-20270101-211730`、`scripts.yaml.bak-aiq139-20270101-211730`、`automations.yaml.bak-aiq139-20270101-212546`、`.storage/lovelace.tv-remote.bak-aiq139-20270101-211754`、`.storage/core.config_entries.bak-llmpromptv4-20270101-211820` / `-212326`、`llm_agent/llm_agent_prompt.bak-v3-20270101-211820.txt` / `bak-v4-20270101-212326.txt`。回滚：覆盖回上述备份（旧版脚本忽略 `pinned` 字段）→ `check_config` + 重启；恢复自动档位 `ai_quiz.py level auto`。

## 7. 5.4.9（456）儿童模式退出收口 + 修改家长密码（2027-01-01 深夜，用户 141）

**背景**：孩子知道答题页右上角「家长」按钮的 PIN，会自己输密码退出儿童模式；用户选择「保留按钮 + 堵死退出」：按钮留着，但孩子在电视上输对 PIN 也退不出、加不了时。

**电视端改动**：
- `KidsMode.kt`：Kids 模式 `granting` 且 `Restricted.kind == Kids` 时只显示 `kids_parent_phone_title`「请在家长手机上操作」+ `kids_parent_phone_hint`「退出儿童模式或增加观看时间，请让家长在手机上的 HA 面板或飞书里操作。」+ 单按钮 `kids_parent_phone_back`「返回」；加时 15/30/60 / 今天不限 / 退出儿童模式仅对 Elders 保留。
- `ControlCenter.kt` `KidsPage`：Kids 页面只留提示文字，不再有 `cc_elders_leave` 退出；Elders 不变。
- `WallpaperSheet.kt` `PinChoice` + `HomeScreen.kt` `onChangePin`：已设 PIN 时第二个芯片为「修改密码」（`st_pin_change`），流程 `PinMode.Verify`（旧 PIN）→ `PinMode.Create`（两遍新 PIN，数字 / UDLR 方向键），不关 Kids。儿童模式运行中设置入口仍被原有 `Restricted.active` 屏蔽（点齿轮无反应），电视上改密码需先在家长手机端退出 Kids。
- `PhoneServer.kt`：`/api/kids/pin` 加入 `profileCommand`；`POST /api/kids/pin`（`X-Aerial-Pin` = 旧 PIN，form `new=<4 位>`，可选 `arrows=1`）→ 形状校验 → `AerialSettings.choosePin` → `pinMatches(new, remote=true)` → `{"saved":true|false}`，失败不写盘。
- 5 语 `strings.xml`：`st_pin_change` / `kids_parent_phone_title` / `kids_parent_phone_hint` / `kids_parent_phone_back`（英文标题撇号写 `parent\'s`，否则 aapt2 报错）。
- 构建与发布：日本构建机 `:app:assembleStandardRelease` 得 `HaloTV-5.4.9-kids-ha-standard-jp.apk`（7,373,290 字节，SHA256 `006f3e44707f8cd08e07276b08bb1caa17c67801b66a032572644b2b2a1b320b`，签名同 5.4.8），GitHub Release `kids-v5.4.9`。

**本机 PIN 轮换与 HA 同步**：出厂 / 尚无 PIN 时默认仍为 `0000`；本机已轮换为新 4 位密码，**明文不入仓库与文档**（只在本机 `~/.workbuddy/tmp/halotv_ai/pin549.txt` 与家长对话）。NAS `configuration.yaml` 9 处 `X-Aerial-Pin`（`halotv_kids_enter/start/leave/allow/questions_save`、`halotv_quiz_arm/restore/trigger/dismiss/auto_read`）+ `llm_agent/ai_quiz.py`（`TV_AI_PIN` 默认值 / docstring）+ `llm_agent/quiz_stats.py`（`QUIZ_TV_PIN` 默认值）全部同步新 PIN，`touch` + 清 `__pycache__` 后 `homeassistant.restart`（约 24s 恢复）；备份 `*.bak-pin549-20270101-225314`。

**验收**：
- 电视 5.4.8 → 5.4.9 覆盖安装 `versionCode=456 / versionName=5.4.9`；答题页「家长」输旧 PIN 只出「请在家长手机上操作」+「返回」，无加时 / 退出；返回回到题面，`dismiss(leave=0)` 后 Kids 仍 active。
- `/api/kids/pin`：`new=12` → `saved:false`；新 4 位 → `saved:true`；旧 `0000` `unlock` → `pinRight:false`，新 PIN → `pinRight:true`。
- HA 用新 PIN：`rest_command.halotv_quiz_trigger` 200 → 电视 `kids.lock="break"`；`dismiss(leave=0)` 后 `active=true / quizSubject=16 / quizAutoRead=true`。
- 与装前快照 diff：`kids` 仅 `usedMin` 增长，`candidates 26 / apps 21` 全一致，`halo.version 5.4.8→5.4.9`。
- **注意**：HA 重启或唤醒电视后媒体状态变化会触发 `tv_halotv_kids_sync`——`input_boolean.dian_shi_pin_dao_suo_ding` 为 off 时会调 `leave` 退出 Kids 并复位 `quizSubject=0`；为 on 时会 `pm disable-user` 禁用 6 个娱乐 App。恢复：`POST /api/kids/start` + `POST /api/kids/config editOnly=1`（`quizSubject=16&quizQuestionCount=10&quizPassCount=8&quizDifficulty=0&quizAutoRead=1`），锁开关恢复装前值。
