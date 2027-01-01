# HaloTV 5.4.8 · AI 智能出题（题型 16 + 独立 AI 题库 + 动态标题）

> 2027-01-01 加。适配 APK：`HaloTV-5.4.8-kids-ha-standard-jp.apk`（versionName 5.4.8 / versionCode 455）。
> 目标：**原来的按原来的，AI 的按 AI 的**——原「HaloTV 儿童答题」面板（内置题 0–6 + 幼儿题 11–15 + 家长自建题 7–10）一点不变；新加一块独立的「HaloTV · AI 智能出题」面板，每次点按钮让飞书智能体同款模型**现场出全新一批题**，推到电视开考。

## 1. 两套怎么区分

| | 原来的「HaloTV 儿童答题」 | 新增「HaloTV · AI 智能出题」 |
|---|---|---|
| 面板位置 | 小米电视页第 3 块（蓝） | 小米电视页第 4 块（粉，紧挨在儿童答题后面） |
| 题目来源 | 电视内置题库 + 家长自建题库（`halo_parent_questions_v1`） | 每次现场调模型网关生成，上传到**独立 AI 题库**（`halo_ai_questions_v1`，最多 200 题） |
| 题型 ID | 0–6、7–10、11–15 | **16**（`QuizOptions.AI_QUIZ`，只由 HA 触发；电视自己的题型设置里不出现，避免误选） |
| 选择器 | `input_select.halotv_quiz_subject / difficulty / question_count / pass_count`（原样保留） | `input_select.halotv_ai_topic`（综合/数学/语文/英语/常识/逻辑/科学）+ `input_select.halotv_ai_count`（5/10/15/20/30） |
| 按钮 | 立即出题（`script.halotv_quiz_now`）/ 退出答题 | AI 出题（推到电视）（`script.halotv_ai_quiz_now`）/ 清空 AI 题库（`script.halotv_ai_quiz_clear`） |
| 难度 | 内置题 跟随学段/基础/中等/挑战；幼儿/自建不分难度 | 不分难度（`difficulty=0`） |
| 电视页标题（5.4.8） | 综合 → `趣味答题`；具体题型 → 题型名（如 `数学`、`数一数`、`识图`、`20 以内加减`） | `智能出题` |
| 答题后 | 推飞书报告 + 计入 `quiz_stats`，连续 2 轮 ≥95% 自动换题型/升难度/加题量 | 同样推飞书报告 + 计入 `quiz_stats`；但**不自动改下一轮设置**（保持 `quizSubject=16` 和原题量，只记录成绩与熟练度） |
| 家长自建题库 | 自己用，不受 AI 影响 | 不动 `halo_parent_questions_v1`，AI 题也不会混进内置/自建池 |

> 注意：`quiz_stats.py` 已把 `(16, "AI 智能出题")` 加入 `SUBJECTS`；`decide()` 遇到 `cur_sub == 16` 直接原样返回（`changes: {}`、`reasons: ["AI 智能出题每轮现场出新题，不自动调整下一轮设置"]`），避免自适应把电视从 AI 模式切回内置题型或改乱难度/题量。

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
| `show`（默认） | 输出一行 JSON 状态：`headline / ok / running / count / topic / pass_count / model / seconds / updated / error`；若状态卡在 `running` 且锁文件超过 `AI_QUIZ_LOCK_SECONDS`（默认 180s）自动标成「AI 出题中断（可重新出一轮）」 |
| `gen <count> <topic_b64> [pass_count]` | 互斥锁（`ai_quiz_state.lock`，防连点）→ 从 `tv_ai_pair.llm_creds()` 取网关地址 / Key / 模型 → 调 `/chat/completions` 出题（最多 3 次补题；题量 ≤5 要求全出，>5 至少出 60% 且 ≥5）→ 校验 + 选项重排 → `POST /api/kids/ha/ai-bank` 上传 → `POST /api/kids/ha/quiz` `subject=16&questionCount=N&passCount=round(0.8N)&difficulty=0&autoRead=<沿用电视当前 quizAutoRead>` → 写状态并打印 |
| `draft <count> <topic_b64>` | 只生成并打印题目 JSON，不碰电视（调试用） |
| `clear` | `POST /api/kids/ha/ai-bank clear=1` 清空电视 AI 题库并把状态改成「AI 题库已清空（下次出题会重新生成）」 |

- 主题：`综合 / 数学 / 语文 / 英语 / 常识 / 逻辑 / 科学`（`TOPIC_HINT` 里各带学段提示；也支持任意 ≤80 字自定义主题，base64 传参）。
- 出题提示约束：4 选项单正确、题干 ≤40 汉字（56 字符）、选项 ≤12 汉字（18 字符）、单行无 emoji/引号/LaTeX、不要「以上都对/都不对」、去重、答案位置均匀、答案唯一无争议；返回 `[{"prompt","options":[...],"answer":0}]`。
- 环境变量：`AI_QUIZ_STATE_DIR`（状态/锁目录，默认脚本目录）、`TV_AI_BASE`（默认 `http://192.168.8.103:8790/d45w74hz`）、`TV_AI_PIN`（默认 0000）、`AI_QUIZ_STORAGE`（非容器路径跑时传 `core.config_entries` 路径）、`AI_QUIZ_TIMEOUT`（默认 120s）。
- 依赖 `tv_ai_pair.llm_creds()`：用的就是「HaloTV · AI 接入」里配好的飞书智能体网关（`http://192.168.8.11:3065/v1`，电视经旁路由转发；公网 `https://wb.2582580.xyz/v1` 由 `TV_AI_TV_BASE` 切换），**不用单独配 Key**。

### `configuration.yaml` / `scripts.yaml` / 面板

完整可粘贴片段见 `halotv-54-example.yaml`，要点：

- `command_line` 加 `sensor.halotv_ai_quiz`（`/usr/local/bin/python3 /config/llm_agent/ai_quiz.py show`，`scan_interval: 5`，`json_attributes` 列全 10 个字段）。
- `input_select` 加 `halotv_ai_topic`、`halotv_ai_count`（与原来 `halotv_quiz_*` 分开）。
- `shell_command` 加 `halotv_ai_quiz_gen`（`timeout 170 ... ai_quiz.py gen "{{ count | default(5) }}" "{{ topic | default('') | base64_encode }}"`）和 `halotv_ai_quiz_clear`。
- `scripts.yaml` 加 `halotv_ai_quiz_now`（把面板选的主题/数量传给 shell_command，完成后刷新 `sensor.halotv_ai_quiz` / 儿童状态实体）和 `halotv_ai_quiz_clear`。
- `customize` 加 `sensor.halotv_ai_quiz: friendly_name: "儿童电视桌面·AI 智能出题"`。
- Lovelace「小米电视」视图（`url_path: tv-remote`）新增面板 **`HaloTV · AI 智能出题`**（`tone: pink`，`span: 2`，插在「HaloTV 儿童答题」后面）：状态文字（JS 模板 `attr(...) || ...`，不能用 Jinja 的 `state_attr`）、主题/数量两行选择器、按钮「AI 出题（推到电视）」「清空 AI 题库」、状态行、折叠说明。
- `quiz_stats.py`（5.4.8 配套）：`SUBJECTS` 增加 `(16, "AI 智能出题")`，`decide()` 遇到 16 不自动调参（见上）。

## 4. 怎么用

1. 打开 HA → 总览（tv-remote）→ 小米电视 → **「HaloTV · AI 智能出题」**（粉色那块，在「HaloTV 儿童答题」下面）。
2. 选主题（如 数学 / 综合）和数量（5–30 题）→ 点 **「AI 出题（推到电视）」**。
3. 等待约 10–30 秒（面板第一行显示「正在出题…（数学 · 5 题）」，`sensor.halotv_ai_quiz` 每 5 秒轮询）。成功后电视自动解锁并弹出 AI 题，标题显示 **智能出题**。
4. 答完/退出后照常推飞书答题报告、计入答题成长；AI 轮次不会自动改下一轮题型/难度/题量。
5. 再点一次会**重新生成一批并覆盖**上一批 AI 题；「清空 AI 题库」只清 AI 题。想用原来的题库，直接用「HaloTV 儿童答题」面板（立即出题），两边互不影响。
6. 电视页标题变化：出「数一数」显示 **数一数**、「识图」显示 **识图**、数学显示 **数学**……综合仍显示 **趣味答题**；AI 显示 **智能出题**。

## 5. 验收记录（2027-01-01，真机小米电视）

- 安装 `HaloTV-5.4.8-kids-ha-standard-jp.apk`（7,370,549 字节，SHA256 `eb6741ea2ece623fa63775cce1b31a25242b5ba6fed3238ff61f4e92503c619a`，签名 `626bc0b3…` 校验通过；覆盖电视上已装的 5.4.7 / `versionCode 454`）：`dumpsys package` 显示 `versionCode=455 versionName=5.4.8`；原题库 / 白名单（`allowed` 4 项）/ 出题设置（`subject=14 count=50 pass=30 autoRead=True`）原样保留。
- `/api/state`：`kids.quizSubjects` 17 项含 `[16,"AI 智能出题"]`；`kids.aiQuiz={count:0,updated:0}`。
- 真实网关（`baipiao`）出题：`gen 5 数学` 出 5 道数学题并推电视成功（19.0s / 25.4s 两轮）；电视弹出「下面哪个数最大 / 18 19 11 17」等题。
- 用已知答案题库（5 道算术，全对）走完 `subject=16` 一轮：结算页「答题通过！答对 5 / 5 题」，`quiz_stats.jsonl` 新增 `{"subject":"AI 智能出题","subject_id":16,"correct":5,"total":5,"passed":true,...}`；`sensor.halotv_quiz_growth` 第 7 轮 growth_text 含「AI 智能出题 ★★★★★ 100.0%」、下一轮「AI 智能出题 · 不分难度 · 5 题」、调整原因「AI 智能出题每轮现场出新题，不自动调整下一轮设置」；电视 `quizSubject` 保持 16 未被切走。
- `ai_quiz.py` 开考时沿用电视当前 `quizAutoRead`（修复了初版写死 `autoRead=0` 会偷偷关掉自动朗读的问题）；清空 AI 题库后状态回到「还没出过 AI 题」。
- **5.4.8 动态标题实测**（小米电视，装机后依次触发 + `screencap` 核对）：`subject=14` → 标题「数一数」；`subject=11` →「识图」；`subject=0` →「趣味答题」；`subject=16`（上传受控 3 题 AI 题库 `1+1 / 2+2 / 3+3`）→「智能出题」，题面取自 AI 题库且选项乱序（`2 + 2 等于几？` 选项按 5/3/4 排列）；`subject=7` →「大班第一学期（全套）」（AutoSize 自动缩排，未溢出）。截图留在本机 `tmp/halotv_ai/shot_548_{counting,pictures,all,ai,bigclass}.png`。
- 测试后恢复电视 kids 配置（`quizSubject=14 / quizQuestionCount=50 / quizPassCount=30 / quizDifficulty=0 / quizAutoRead=True`）并清空 AI 题库（`kids.aiQuiz={count:0,updated:0}`）；与测试前快照逐键 diff 仅剩 `halo.version 5.4.7→5.4.8` 及内存余量、天气温度、桌面 stamp 等波动项，`kids` 全键一致。

## 6. 备份与回滚

- NAS 配置备份：`configuration.yaml.bak-aiq-<ts>`、`scripts.yaml.bak-aiq-<ts>`、`llm_agent/quiz_stats.py.bak-aiq-<ts>`、`llm_agent/ai_quiz.py.bak-aiq-<ts>`、`.storage/lovelace.tv-remote.bak-aiq-<ts>`。
- 回滚 APK：`adb install -r HaloTV-5.4.6-installed-before-547.apk`（电视现装 5.4.6 的原样备份，MD5 与 release 5.4.6 一致）；5.4.7/5.4.8 只是新增 16 号题型和 AI prefs，回滚不会动 `halo_parent_questions_v1`。
- HA 回滚：把上述 `.bak-aiq-<ts>` 覆盖回去并 `homeassistant.reload_all`，Lovelace 面板可从 `.bak-aiq-<ts>` 恢复。
- 改 HA 配置前可先 `POST /api/config/core/check_config` 校验；Lovelace 不要手改 `.storage`，用 WebSocket `lovelace/config/save`。
