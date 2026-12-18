# douyin-pipeline · 短视频一条龙

给 AI 一条链接、一个剧本、或一句话，它帮你做成一条短视频：分析、写剧本、分镜、定妆、生成视频、做封面、打包发布文案，一条龙走完。

## 安装

把这句话发给你的 AI Agent（Claude Code / Muse / Codex 等）：

```text
帮我安装这个 skill：https://github.com/AtomHH86/douyin-pipeline
装到你的 skills 目录（如 ~/.claude/skills/douyin-pipeline），装好后告诉我怎么用。
```

## 使用

装好后这样说，任选一种：

```text
一条龙，复刻这条：<视频链接>
一条龙，按这个剧本做一条：<剧本>
一条龙，一句话：<你的创意>
```

AI 会一步步做，每一步先给你确认：方案 → 人物定妆 → 逐段生成视频 → 封面 → 打包。
最后给你一个文件夹：成片 + 封面 + 发布文案，直接发。

## 规则

- 复刻只借结构，人物台词全改，不照搬。
- 每段视频画面和声音都检查过才往下走。
- 要花钱生成前，AI 先问你。

## 说明

- 全部依赖已打包在仓库里（vendor/ 单份），不用再装别的；个人配置改 `references/config.md`。
- AI 没有图片/视频生成能力也能用：它出全套提示词包，一步步指导你在即梦/可灵等工具生成，你把结果发回给它验收打包。
- 细节见 `references/templates.md` 与 `references/lessons.md`，开源来源见 `references/sources.md`。

MIT License
