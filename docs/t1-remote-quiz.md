# 斐讯 T1 盒子也接上 HaloTV 儿童答题 / AI 智能出题（HA 遥控面板）

> 2027-01-02 加。小米电视那边的「HaloTV 儿童答题 + AI 智能出题」面板照旧不动；这里是在 `tv-remote` 仪表盘的 **T1 盒子** 视图里新增一套**属于 T1 自己**的答题 / AI 出题面板，直接用 HA 控制 T1 弹题。T1 与小米电视的出题设置、AI 题库、AI 难度档位**完全独立**。

## 1. 面板在哪、有什么

HA 侧边栏 → 遥控器（`tv-remote` 仪表盘）→ **T1 盒子** 视图，最下面新增一块面板：

**HaloTV T1 儿童答题**（`mdi:book-open-variant`，蓝色，占两列），共 12 个 block，与小米电视面板结构一一对应，但实体和脚本全部是 T1 专属：

| 区块 | 内容 |
|------|------|
| 帮助（折叠） | 题库 / 出题与过关规则（T1 版；不含小米电视答题成长） |
| 出题选择器 | `input_select.t1_quiz_subject`（出题类型）、`t1_quiz_difficulty`（难度，随题型切换选项）、`t1_quiz_question_count`（题量 5–100 / 答完本题型 / 无限制）、`t1_quiz_pass_count`（过关数） |
| 操作按钮 | **立即出题** → `script.t1_quiz_now`；**退出答题** → `script.t1_quiz_exit` |
| 状态行 | `binary_sensor.halotv_t1_kids_active`（运行中/未进入）、`sensor.halotv_t1_kids_state`（当前题量 / 过关数 / 难度） |
| AI 选择器 | `input_select.t1_ai_level`（自动或 L1–L5）、`t1_ai_topic`（16 主题）、`t1_ai_count`（5–30）、`input_text.t1_ai_custom_topic`（自定义要求 ≤80 字） |
| AI 按钮 | **AI 出题（推到电视）** → `script.t1_ai_quiz_now`；**清空 AI 题库** → `script.t1_ai_quiz_clear`；**应用难度** / **降一档** / **清空自定义** → `script.t1_ai_quiz_level_apply` / `t1_ai_quiz_level_down` / `t1_ai_quiz_custom_clear` |
| AI 状态 | `sensor.t1_ai_quiz`（最近一轮 / 当前档位 / 是否手动锁定）、`sensor.t1_ai_access`（T1 电视端 AI 接入状态）+「刷新状态」按钮；折叠帮助 `t1_ai_help` |

> T1 面板暂不放「答题成长」——成长统计/飞书报告仍只归小米电视那套（T1 的答题不上报成长）。

## 2. T1 新增的 HA 实体与服务

### 输入控件（`configuration.yaml`）

- `input_boolean.t1_quiz_auto_read`：T1 答题自动朗读（与 T1 电视端状态双向同步）
- `input_select.t1_quiz_subject` / `t1_quiz_difficulty` / `t1_quiz_question_count` / `t1_quiz_pass_count`
- `input_select.t1_ai_topic` / `t1_ai_count` / `t1_ai_level`
- `input_text.t1_ai_custom_topic`

### 状态实体

| 实体 | 来源 | 说明 |
|------|------|------|
| `binary_sensor.halotv_t1_kids_active` | `rest` YAML → T1 `/api/state`（2s） | T1 是否在儿童模式/答题 |
| `sensor.halotv_t1_kids_state` | 同上 | 状态文案 + `kids` 全部属性（`quizSubject` / `quizQuestionCount` / `quizPassCount` / `quizDifficulty` / `quizAutoRead` …） |
| `sensor.t1_ai_quiz` | `command_line`（5s） | `AI_QUIZ_STATE_DIR=/config/llm_agent/t1 ai_quiz.py show` |
| `sensor.t1_ai_access` | `command_line`（15s） | `TV_AI_BASE=…135… TV_AI_STATE_DIR=/config/llm_agent/t1 TV_AI_NO_HOST_MAP=1 tv_ai_pair.py auto` |

注意：`rest` YAML 实体的 entity_id 由 `name` 生成，所以是 `sensor.halotv_t1_kids_state` / `binary_sensor.halotv_t1_kids_active`（不是 `t1_kids_state`）。

### rest_command（`configuration.yaml`）

- `rest_command.t1_quiz_trigger` → `POST http://192.168.3.135:8790/d45w74hz/api/kids/ha/quiz`（payload 模板读 T1 四个 input_select + `input_boolean.t1_quiz_auto_read`）
- `rest_command.t1_quiz_dismiss` → `POST …/api/kids/ha/quiz/dismiss`（`leave=1`，一次收起题面并退出儿童模式）
- `rest_command.t1_quiz_auto_read` → `POST …/api/kids/ha/quiz/auto-read`

请求头 `X-Aerial-Pin` 取 **T1 当前的家长 PIN**（写在本地 `configuration.yaml`，不写入本仓库）。

### shell_command（T1 AI 出题）

`t1_ai_quiz_gen` / `t1_ai_quiz_clear` / `t1_ai_level_set|auto|up|down`。**注意 `shell_command` 是直接 exec 的，不经过 shell，环境变量必须用 `/bin/sh -c '…'` 包一层**，例如：

```yaml
t1_ai_quiz_gen: >-
  /bin/sh -c 'AI_QUIZ_STATE_DIR=/config/llm_agent/t1 AI_QUIZ_LOG=/config/llm_agent/t1/ai_quiz_gen.log
  TV_AI_BASE=http://192.168.3.135:8790/d45w74hz TV_AI_PIN=<T1 家长 PIN>
  /bin/sh /config/llm_agent/ai_quiz_gen_bg.sh "{{ count | default(5) }}" "{{ topic | default('') | base64_encode }}"'
```

其余命令同理。`ai_quiz.py` / `ai_quiz_levels.py` / `tv_ai_pair.py` 原本就支持这些环境变量；本次只加了两处小改：

- `llm_agent/ai_quiz_gen_bg.sh`：日志路径支持 `AI_QUIZ_LOG`（T1 用 `llm_agent/t1/ai_quiz_gen.log`；不设仍走原 `ai_quiz_gen.log`，小米电视不受影响）
- `llm_agent/tv_ai_pair.py`：`TV_AI_NO_HOST_MAP=1` 时不做 `192.168.3.222 → 192.168.8.11` 替换（T1 与 NAS 同在 3.x 网段，直接写 `192.168.3.222:3065`；小米电视仍在 8.x 走旁路由 8.11，行为不变）

T1 的 AI 出题状态文件全部落在 `/config/llm_agent/t1/`（`ai_quiz_state.json`、`ai_quiz_level.json`、`ai_quiz_last_questions.json`、`ai_quiz_state.lock`、`ai_quiz_gen.log`），与小米电视的 `llm_agent/ai_quiz_*.json` 完全隔离。模型凭证仍读 HA 里 `extended_openai_conversation` 的配置，不落盘不打印。

### scripts（`scripts.yaml`）

`t1_quiz_now`、`t1_quiz_exit`、`t1_ai_quiz_now`（支持 `count` / `topic` / `level` 参数）、`t1_ai_quiz_level_set`、`t1_ai_quiz_level_apply`、`t1_ai_quiz_level_down`、`t1_ai_quiz_custom_clear`、`t1_ai_quiz_clear`。

### 自动化（`automations.yaml`）

- `t1_quiz_difficulty_label`：T1 出题类型切换时把 `input_select.t1_quiz_difficulty` 选项切为「不分难度」或 4 档难度（尽量保留原难度档位）
- `t1_quiz_auto_read_sync`：T1 实际 `quizAutoRead` 与 `input_boolean.t1_quiz_auto_read` 双向同步（`sensor.halotv_t1_kids_state` state 触发 + HA start；面板开关变化走 `rest_command.t1_quiz_auto_read`）

## 3. 面板实现与保存方式

- 通过 HA WebSocket `lovelace/config` 读 `tv-remote` 配置 → 克隆小米电视视图里标题为「HaloTV 儿童答题」的 panel → 把 `halotv_*` 实体 / 脚本 / 折叠 id 换成 T1 专有名字，重写帮助文本和状态行（去掉小米电视频道锁 `input_boolean.dian_shi_pin_dao_suo_ding` 与成长 `sensor.halotv_quiz_growth`）→ 追加到 `t1` 视图 `cards[0].panels` 末尾（原 4 个 panel 不动）→ `lovelace/config/save` 保存并回读校验。
- 备份：`.storage/lovelace.tv-remote.bak-t1quiz-20270102`；脚本与快照保留在本地 `tmp/t1remote/`（`patch_t1_dashboard.py`、`before_t1panel_ws.json`、`after_t1panel_ws.json`）。
- HA 配置文件备份：`configuration.yaml.bak-t1remote-20270102-163748`、`scripts.yaml.bak-t1remote-20270102-163748`、`automations.yaml.bak-t1remote-20270102-163748`、`llm_agent/ai_quiz_gen_bg.sh.bak-t1remote-20270102-163748`、`llm_agent/tv_ai_pair.py.bak-t1remote-20270102-163748`。
- 本次全部通过 reload 生效，**没有重启 HA**：`check_config` valid → `input_boolean/input_text/input_select/rest_command/shell_command/rest/command_line/script/automation` 逐个 reload（`rest` 重载时日志会有「Platform rest does not generate unique IDs … halotv_kids_state already exists」告警，是重载旧小米实体时的正常提示，不影响新实体创建）。

## 4. 实测记录（2027-01-02 16:39–16:45）

| 操作 | 结果 |
|------|------|
| 面板「立即出题」（默认 综合 / 5 题 / 过关 4 / 跟随学段 / 自动朗读开） | T1 `kids.active=true lock=break quizSubject=0 quizQuestionCount=5 quizPassCount=4 quizAutoRead=true`，HA `binary_sensor.halotv_t1_kids_active=on`、`sensor.halotv_t1_kids_state=休息中/待答题` |
| 面板「退出答题」 | `dismiss leave=1` → `active=false lock=''`，HA 状态回 `未进入儿童模式` |
| 先选「识图」再「立即出题」 | 难度下拉自动变「不分难度」；T1 收到 `quizSubject=11 questionCount=5 passCount=2`（映射正确） |
| 面板「AI 出题（推到电视）」（默认 综合 / 5 题 / L1 / 自动） | `sensor.t1_ai_quiz` 3s 内显示「正在出题…（综合 · 5 题 · L1 启蒙）」→ 约 24s 完成「AI 题库 5 题 · 综合 · L1 启蒙 · 4/5 过关」；T1 收到 `subject=16 q=5 pass=4 active=true lock=break` |
| AI 档位：下拉选 L2 →「应用难度」 | `sensor.t1_ai_quiz` `level=2 level_pinned=true`，下拉同步 `L2 一年级` |
| 「降一档」 | `level=1 level_pinned=true`，下拉同步 `L1 启蒙` |
| 切回「自动（跟答题表现）」 | `level=1 level_pinned=false level_mode=auto`，下拉同步「自动（跟答题表现）」 |
| 自定义要求填写 →「清空自定义」 | 文本清空为 `''` |
| 「清空 AI 题库」 | `sensor.t1_ai_quiz` 变「AI 题库已清空（下次出题会重新生成）」；不影响小米电视 AI 题库 |
| 恢复 T1 原设置 | `POST /api/kids/ha/quiz` `stage=5&subject=11&questionCount=5&passCount=2&difficulty=0&autoRead=1` + `dismiss leave=1` → `active=false lock='' quizSubject=11 quizQuestionCount=5 quizPassCount=2 quizDifficulty=0 quizAutoRead=true` |

## 5. 维护提示

- 改 T1 的 `X-Aerial-Pin`（例如以后在 T1 设置里改家长密码）时，要同步改 `configuration.yaml` 里 `rest_command.t1_quiz_*` 3 处和 `shell_command.t1_ai_*` 6 处，然后 `check_config` + reload `rest_command` / `shell_command`。
- T1 的 AI 接入状态目前是「未接入」（`sensor.t1_ai_access` = 未接入，reachable=true / supported=true / paired=false）。在 T1 上打开 设置 → 手机 → AI 接入 出配对码，`t1_ai_access` 每 15 秒自动发现并用 HA 的 LLM 配置配对（`TV_AI_NO_HOST_MAP=1`，写入 `http://192.168.3.222:3065/v1`）。不配对也不影响「AI 智能出题」，因为模型是 HA 侧调用、题目经 `/api/kids/ha/ai-bank` 推送。
- T1 没有答题成长统计/飞书报告接入；如后续要做，需要单独给 T1 建 webhook + `quiz_stats.py` 独立 state 目录，别复用小米电视的 `quiz_growth.json`。
