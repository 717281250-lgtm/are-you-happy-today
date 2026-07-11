# 情绪盒子数据结构

建议采用 JSON Lines，每晚一条记录。

```json
{
  "date": "2026-07-12",
  "joy": {
    "moment": "和朋友吃饭、聊天，下午逛博物馆",
    "source": ["friendship", "museum", "leisure"],
    "why_it_mattered": "轻松，有真实的陪伴和兴趣"
  },
  "body": {
    "state": ["sleepy", "tense"],
    "location": ["shoulders", "jaw"],
    "micro_action": "松开牙关、耸肩再放下",
    "change": "更容易启动"
  },
  "unfinished_emotion": {
    "labels": ["anxiety", "self-directed anger"],
    "trigger": "计划没有完成",
    "hidden_need": "保住对自己的信用"
  },
  "open_loop": {
    "surface": "今晚必须把 Skill 做完",
    "catastrophic_prediction": "AI 内容窗口会关闭",
    "actual_need": "做出一个以后能放进作品集的东西",
    "credible_stopping_point": "完成本地 V0.1 仓库"
  },
  "tonight_decision": "完成 V0.1 后洗澡睡觉",
  "tomorrow_first_step": "检查后上传 GitHub",
  "status": "action_tomorrow"
}
```

## 隐私原则

- 默认只记录完成复盘所需的最少信息；
- 不自动记录敏感身份、诊断或与目标无关的私人细节；
- 用户应能查看、修改和删除盒子内容；
- 长期模式分析前应征询用户。
