# Short Video Prompt Skill

**Write AI video prompts like a spec. Verify the result frame by frame.**

[English](#english) · [中文](#中文)

---

## English

Most AI video prompts fail the same way: the generator returns ~10 seconds
of something vaguely related, the person changes face between shots, the
camera teleports, and nobody checks the result against what was asked.

This skill is a practical workflow distilled from real short-video
production — people, landscape, and light animation — for AI agents
(Claude Code, Codex, and other SKILL.md-compatible tools) and for humans
writing prompts by hand:

- **Hard specs first** — duration, frame count, fps, resolution locked
  before any creative writing, with honest disclosure when a spec is met by
  post-processing conversion instead of native generation.
- **Second-by-second staging** — one action per time window, still gaps
  between gestures, framing specified in measurable percentages.
- **Reference roles** — every reference image is exactly one of: identity,
  start frame, or style. Character sheet + keyframe-first anchoring instead
  of feeding a photo straight to the generator.
- **Negative prompts that block known failure modes** — invented text,
  identity drift, outfit swaps, camera jumps.
- **Frame-by-frame verification** — `ffprobe` the output, extract frames at
  each staged timestamp, report deviations with measured numbers.

### Install

Copy `SKILL.md` (and optionally `references/`) into your agent's skills
directory, e.g.:

```bash
git clone https://github.com/lba545752-hub/short-video-prompt-skill.git
cp -r short-video-prompt-skill ~/.claude/skills/
```

Or just read `SKILL.md` and use the prompt skeleton by hand — it works
without any agent.

### Contents

| File | What it covers |
|---|---|
| `SKILL.md` | The full workflow and prompt skeleton |
| `references/verification-checklist.md` | How to check a generated clip against its spec |
| `references/character-consistency.md` | Character sheets and keyframe-first identity anchoring |
| `references/camera-language.md` | Camera moves and continuity constraints |
| `references/examples.md` | Worked prompts: coastal portrait, ferry cabin, multi-shot short |

### License

MIT — see `LICENSE`.

---

## 中文

大多数 AI 视频提示词失败的方式都一样：生成器返回一段约 10 秒、大致相关的画面，人物在镜头之间换脸，机位瞬移，也没人把结果和最初的要求逐项核对。

这个 Skill 是从真实的短视频制作（人物、风景、轻动画）中提炼出的实用工作流，既可给 AI Agent 使用（Claude Code、Codex 等兼容 SKILL.md 的工具），也可供人手写提示词时参考：

- **先锁硬规格**——时长、帧数、帧率、分辨率在动笔前定死；规格靠后期转换达成时如实说明，不冒充原生生成。
- **逐秒分镜**——每个时间窗只放一个动作，动作之间留静止间隙，构图用可测量的百分比写。
- **参考图角色**——每张参考图只能是身份、起始帧、风格三者之一。人物视频先做三视图角色表、再生成关键帧静帧确认长相，最后才动起来，而不是把照片直接喂给视频生成器。
- **负面词堵已知翻车点**——乱入的文字、换脸、换装、机位跳切。
- **逐帧核对**——用 `ffprobe` 查输出参数，按分镜时间点抽帧，用实测数字报告偏差。

### 安装

把 `SKILL.md`（可选带上 `references/`）复制到你的 Agent 技能目录，例如：

```bash
git clone https://github.com/lba545752-hub/short-video-prompt-skill.git
cp -r short-video-prompt-skill ~/.claude/skills/
```

也可以只读 `SKILL.md`，用里面的提示词骨架手写，不依赖任何 Agent。

### 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 完整工作流与提示词骨架 |
| `references/verification-checklist.md` | 如何把生成结果与规格逐项核对 |
| `references/character-consistency.md` | 角色表与关键帧优先的身份锁定 |
| `references/camera-language.md` | 运镜词汇与连续性约束 |
| `references/examples.md` | 实作提示词：海岸人像、渡轮舱内、多镜头短片 |

### 许可证

MIT，见 `LICENSE`。
