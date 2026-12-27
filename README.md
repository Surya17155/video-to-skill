# Video to Skill

Turn a reference video's editing style into a reusable skill for your AI coding agent.

## What is Video to Skill?

Video to Skill is an AI skill, not a video editor. It guides an agent to analyze a reference video and create a distinct, portable video-editing skill. That new skill can help an agent apply a similar editing workflow to new footage.

## How to use it

1. Download this repository (Code > Download ZIP) and extract it. Keep `SKILL.md`, `agents/` and `references/` together.
2. Add the extracted skill folder to your AI coding agent, such as Codex, Antigravity or Claude Code, following that agent's instructions for adding skills.
3. Provide the reference video to the agent as an attachment or an accessible local file path. Ask it to use Video to Skill to turn that video's editing style into a reusable skill.
4. The agent reads the skill and its full workflow, analyzes the reference, then builds and validates a separately named editing skill and delivers it as a ZIP. Review the result; it is not installed automatically.

## Tools to prepare

Before analyzing or editing, check the tools your workflow needs and install them on your system. The right toolchain depends on the task; you may not need every tool below.

- **FFmpeg and FFprobe:** analyze media, prepare audio, encode and verify video.
- **Local Whisper or faster-whisper and a model:** transcribe speech and find word timing.
- **HyperFrames or Remotion:** support layered motion and kinetic typography when the editing workflow calls for them.
- **yt-dlp (optional):** obtain requested online clips or B-roll where downloading and use are permitted.

## What's in this repository

- [SKILL.md](SKILL.md) - the skill's entry point and core instructions.
- [references/workflow.md](references/workflow.md) - the full ten-section process for analyzing a reference and building the new skill.
- [agents/openai.yaml](agents/openai.yaml) - agent-facing metadata.

## Permissions and limits

The skill instructs the agent to preserve source media and existing skills. Local inspection and extraction are allowed, but editing or rendering video, previews, demos, tests involving new compositions, generating new visual assets, spending credits and uploading media externally require specific permission.
