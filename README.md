# Video to Skill

Turn a reference video's editing style into a reusable skill for your AI coding agent.

## What is Video to Skill?

Video to Skill is an AI skill, not a video editor. It guides an agent to analyze a reference video and create a distinct, portable video-editing skill. That new skill can help an agent apply a similar editing workflow to new footage.

## Example videos

These videos demonstrate results created using editing skills developed
with Video to Skill.

### Example 1:

https://github.com/user-attachments/assets/4659682a-d6a4-4cf3-bb29-1029dac959ed

### Example 2:

https://github.com/user-attachments/assets/757b9822-4de9-481b-a7d1-b0810879bba7

### Example 3:

https://github.com/user-attachments/assets/a6b249ee-af10-4474-a6f4-547f3b47d636

### Example 4:

https://github.com/user-attachments/assets/5b603877-5818-489b-ac36-5875fbc8d38e

### Example 5:

https://github.com/user-attachments/assets/66a0acf5-57c4-4e8f-82f4-d5eb36938b34

## Quick start: copy this prompt

Use this with Claude Code, Codex, Antigravity, or another AI agent that can access the repository and your video. Attach your reference video to the agent, or provide an accessible local file path, then copy and send this prompt:

```text
Use Video to Skill from https://github.com/Surya17155/video-to-skill.

Get the repository and install or make the skill available using the method
supported by your environment. Keep SKILL.md, agents/, and references/
together. Read SKILL.md and the complete references/workflow.md, then follow
the workflow using my attached reference video (or the local path I provide).

Analyze the video and create a distinct, portable video-editing skill. Validate
it and deliver the skill as a ZIP. Preserve my original video and existing
skills. Do not install the newly created skill unless I ask.

Ask me only for missing access or required information. If your environment
cannot install skills, access the repository or inspect the video, explain the
limitation and the steps I need to take. Ask for specific permission before
editing or rendering video or previews, generating visual assets, spending
credits, or uploading my video to an external service.
```

The agent needs access to the repository, the reference video, and suitable local analysis tools. Its ability to install skills and analyze video depends on its environment; it may ask you to provide access or install missing tools.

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
