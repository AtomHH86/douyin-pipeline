# douyin-pipeline · 短视频一条龙流水线 Skills

把一条短视频从想法做到发布包的标准化 Agent Skills 包。三种入口，七个环节，每个环节一份子 skill。

## 环节路径

```
入口A 复刻（视频链接） ─→ 01 视频分析 ─┐
入口B 剧本（现成剧本） ────────────────┤
入口C 一句话（创意/选题）→ 扩写剧本 ───┘
        ↓
02 剧本（评估/改写/声纹）
        ↓
03 分镜与提示词（拆到镜/素材编号C·S·P/连戏锁定词）
        ↓
04 视觉资产（人物定妆/场景图/道具图）
        ↓
05 视频生成（长视频规则：同场景连贯/段长由剧本定/逐段双验收）
        ↓
06 包装组装与封面（字幕/BGM/封面三选一锁定风格）
        ↓
07 打包发布与复盘（一视频一文件夹：成片+封面+文案）
```

## 目录

- `SKILL.md` 总控：铁律、入口判定、检查点
- `skills/01-07/` 各环节子 skill（标准 SKILL.md 格式，可单独安装使用）
- `references/pipeline-playbook.md` 完整细则与模板库

## 依赖（全包，无需另外安装）

全部依赖随包分发在 `vendor/`，且每个分支 skill 内含本环节完整脚本与资料（单独拷贝任一 `skills/0X/` 即可独立使用），克隆即用：drama-skills（剧本，MIT）、handraw-style（封面编号库，保留作者出处）、long-video（长视频规则）、video-code-studio（拆解探针，MIT）。详见 `vendor/README.md`。其余开源方法已吸收进各子 skill，来源见 `references/sources.md`。

## 四条铁律

1. 只借结构不照搬，全要素改写。
2. 同场景连贯成段，段长由剧本定，不强制固定秒数。
3. 每段画面+声音双验收，声音转写核对防串音。
4. 每段先有分镜脚本，拆到镜写清动作方向，验收逐镜核对。


## 安装指南

全包分发，无需另外安装依赖技能。克隆仓库后按你的 Agent 环境三选一：

### 方式一：整包安装（推荐）

```bash
git clone https://github.com/AtomHH86/douyin-pipeline.git
# Claude Code
cp -r douyin-pipeline ~/.claude/skills/
# Muse / 其他支持 SKILL.md 的 Agent：放到其 skills 目录，如
cp -r douyin-pipeline ~/workspace/custom-skills/
```

装好后对 Agent 说「一条龙」并给视频链接 / 剧本 / 一句话创意即可触发；总控 `SKILL.md` 会按入口路由到对应环节子 skill。

### 方式二：只装单个环节

每个分支 skill 都是完整版（脚本与资料已整合在内），单独拷贝即可独立使用：

```bash
git clone https://github.com/AtomHH86/douyin-pipeline.git
cp -r douyin-pipeline/skills/02-script ~/.claude/skills/   # 例：只要剧本环节
```

### 方式三：不装，直接用

把仓库路径告诉 Agent，让它先读 `SKILL.md` 与 `references/pipeline-playbook.md`，再按环节读 `skills/0X/SKILL.md` 执行。适合临时试用。

### 环境要求

- Agent 需支持 SKILL.md 技能格式（Claude Code、Muse、Codex 等）。
- 环节 01 拆解探针脚本需 Python 3.9+ 与 ffmpeg/ffprobe（`skills/01-video-analysis/scripts/`）。
- 视频/图片生成需 Agent 自带生成工具或你自己的模型 API；本包只含方法、提示词与脚本，不含模型与密钥。
- 付费生成前请先确认费用与额度。

### 验证安装

对 Agent 说：「用一条龙，入口C，一句话：她发现老公偷偷做了亲子鉴定」。它应先扩写剧本梗概并过剧本评估清单，而不是直接生成视频——说明总控与环节 02 已生效。

## License

MIT
