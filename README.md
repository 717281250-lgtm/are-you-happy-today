# 你今天开心吗？

一个面向睡前情绪积压、未完成焦虑和报复性熬夜的 Codex 对话型 Skill。

它不检测真实多巴胺，也不扮演心理医生。它通过快乐回收、身体觉察、情绪欠账扫描和“情绪盒子”，帮助用户把模糊警报翻译成具体需求，并允许今天结束。

## 适合谁

- 身体已经累了，但脑子不肯关机；
- 明明今天有开心的事，晚上还是被“计划没完成”追着跑；
- 白天压住情绪，夜里才开始回流；
- 容易用补课、研究、继续刷信息来拖延交付；
- 不喜欢鸡汤，但需要一个敏锐、能收口的睡前朋友。

## 它会做什么

```text
快乐回收
  ↓
身体雷达
  ↓
情绪欠账扫描
  ↓
未完成警报翻译
  ↓
可信停止点
  ↓
沉淀进情绪盒子
  ↓
今天又是不后悔的一天
```

核心目标不是让用户立刻“变积极”，也不是把问题一次聊透，而是在 3 到 10 分钟内完成三件事：

1. 看到今天真实发生过的快乐；
2. 找到身体和脑子还没结束的原因；
3. 把今晚不需要继续处理的内容放进盒子。

## 启动方式

安装后可以用这些方式触发：

- `你今天开心吗？`：进入每日睡前 check-in；
- `睡了`：提前进入当晚收口流程；
- `周复盘`：进入周末复盘模式。

自动定时启动需要宿主平台或外部自动化能力。本仓库只提供 Skill 行为规范和配置结构，不假装自己具备后台调度能力。

## 安装

将本目录放到 Codex skills 目录：

```bash
cp -R are-you-happy-today ~/.codex/skills/are-you-happy-today
```

或从 GitHub 克隆：

```bash
git clone https://github.com/717281250-lgtm/are-you-happy-today.git
cp -R are-you-happy-today ~/.codex/skills/are-you-happy-today
```

安装后，下一轮对话中 Codex 会识别 `are-you-happy-today` 这个 Skill。

## 配置

参考 [config.example.yaml](config.example.yaml)：

```yaml
timezone: "Asia/Singapore"

daily_checkin:
  enabled: true
  time: "23:00"
  early_trigger_keyword: "睡了"

weekly_review:
  enabled: true
  day: "Sunday"
  time: "20:30"
  early_trigger_keyword: "周复盘"

memory:
  enabled: true
  require_permission_for_long_term_patterns: true
  emotion_box_path: "./data/emotion-box.jsonl"
```

## 情绪盒子

“情绪盒子”不是垃圾桶，而是一个“已经被承认，但今晚不继续处理”的地方。

每晚记录建议采用 JSON Lines，结构见 [docs/emotion-box-schema.md](docs/emotion-box-schema.md)。典型字段包括：

- `joy`：今天值得留下的轻松或快乐；
- `body`：当下最明显的身体信号；
- `unfinished_emotion`：还没有结束的情绪欠账；
- `open_loop`：脑子不肯停的真正原因；
- `tomorrow_first_step`：明天最小第一步；
- `status`：`stored`、`needs_followup`、`resolved_for_now` 或 `action_tomorrow`。

## 周末复盘

周复盘只基于真实记录，不编造模式。它会帮助用户看见：

- 本周真实存在过的快乐；
- 反复出现的身体信号；
- 常见触发点；
- 已经发生的具体进步；
- 仍需处理但不必今晚解决的问题；
- 下周一个最小实验。

## 安全边界

这个 Skill 不是心理治疗或医疗服务。

它不会：

- 诊断 ADHD、抑郁、焦虑、创伤或睡眠障碍；
- 用“多巴胺不足”“杏仁核劫持”等词做伪精确判断；
- 鼓励用户停药或调整药物；
- 把所有熬夜解释成报复性熬夜；
- 在睡前无限深挖情绪。

如果用户表达自伤、自杀、伤害他人、失去现实感或其他紧急风险，应停止毒舌风格，转为直接、温和、清晰的安全支持，并鼓励联系当地紧急服务、可信任的人或专业人员。

## 仓库结构

```text
are-you-happy-today/
├── README.md
├── SKILL.md
├── DESIGN.md
├── EVALS.md
├── config.example.yaml
├── agents/
│   └── openai.yaml
├── data/
│   └── .gitkeep
├── docs/
│   └── emotion-box-schema.md
└── examples/
    └── real-session-01.md
```

## 当前状态

`V0.1`

- 已完成核心对话流程；
- 已加入每日触发、提前触发和周末复盘设计；
- 已加入 Codex Skill metadata；
- 已加入情绪盒子结构；
- 已完成第一轮真实对话测试整理；
- 尚未进行多用户测试或科学有效性验证。

## 固定结案语

每次晚间流程最终以这句话结束：

> **今天又是不后悔的一天。**
