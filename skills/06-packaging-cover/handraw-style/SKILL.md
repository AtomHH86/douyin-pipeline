---
name: handraw-style
description: 手绘风格与封面/配图设计（yang0/handraw-style，https://github.com/yang0/handraw-style）。365 种视觉风格编号 + 194 种排版图型 + 36 种主题色；文章与视频封面设计模式。以后封面/配图都用它：先提炼摘要与受众，选定风格编号+主题色锁定不漂移，注入「视频封面设计，网感强，吸引人眼球。先设计隐喻再出图，主标题明显，小字少或者没有小字。其他你帮我设计。」再出图。海哥 2026-12-18 定。
---

# handraw-style（本地安装说明）

来源：yang0/handraw-style（保留作者与仓库出处，作者许可自由使用/商用）。
安装范围（2026-12-18 审查后）：只装文本与数据，不装脚本——仓库 scripts/ 含网络抓取（scrape_tweet/discourse_client）与文件操作，未审查通过前不运行；gallery JS 未装。
- `article-cover-designer/SKILL.md`：封面设计模式（摘要/受众/画幅/隐喻指令）。
- `handdraw-style-prompter/SKILL.md` + `references/`：风格/排版/主题色编号库数据。
- `STYLES.md` / `COLORS.md` / `LAYOUTS.md`：图鉴速查。

用法：封面/配图任务先读 article-cover-designer，按视频封面模式组装提示词；风格从 STYLES.md 选编号、主题色从 COLORS.md 选 C 编号，同一系列锁定同一组合。
