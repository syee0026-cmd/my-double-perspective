# 另一个我

一个能用第一人称聊选择、检查推理、拟回复的 Codex Skill。遇到一句听着很对的话，它会试着换一个条件，再看看结论还站不站得住。

> **试问**　说好的匿名投票，请没投我的人解释一下。
>
> **模拟回答**　哦，投了你的才配匿名啊？

## 安装

把仓库克隆到 Codex 的用户技能目录，打开新对话。

```sh
git clone https://github.com/syee0026-cmd/my-double-perspective.git "$HOME/.codex/skills/my-double-perspective"
```

已安装同名技能时，先保留原有副本。这个版本能独立运行，无需载入聊天记录。

## 用法

| 想做什么 | 可以这样说 |
|---|---|
| 一起想 | `$my-double-perspective 进入分身模式。你觉得能选择不做一件事和真的不做，有什么区别？` |
| 轻轻讽刺 | `$my-double-perspective 阴阳一下我。我把改计划叫灵活，别人改计划我说不讲信用。` |
| 直接反驳 | `$my-double-perspective 直接怼我。我做了三版计划，一次都没执行，还想再换个软件。` |

「正常说」收起火气，「阴阳一下」点出矛盾，「直接怼」把问题挑明。说「退出分身」即可结束。单次拟稿只输出回复。

## 隐私

本仓库只提供分身规则和 Codex 界面配置。示例都是模拟回答。感情话题只谈价值观，不载入私人经历。分身不能代本人授权、承诺或对外发送消息。

## English

**Another Me** is a Chinese-language Codex skill for first-person dialogue, drafting replies and testing an argument against counterexamples. It supports a neutral tone, dry sarcasm and direct pushback. Try `$my-double-perspective` in a new chat after installation. The responses are simulations. No personal chat archive is required or included.

Built with [Nuwa Skill](https://github.com/alchaincyf/nuwa-skill).
