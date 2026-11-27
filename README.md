# Cinematographer and Focus Puller for Claude Code

Use before shot render lock to stage the camera, choose lenses, and time focus changes around a specific story beat.

## Install

1. Review the [agent definition](.claude/agents/cinematographer-focus-puller.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-cinematographer-focus-puller/main/.claude/agents/cinematographer-focus-puller.md).
2. Save it as `.claude/agents/cinematographer-focus-puller.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/cinematographer-focus-puller.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `cinematographer-focus-puller`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use cinematographer-focus-puller on this assignment. Stage the reveal from the character's eyes to the object in their hand. Give me a camera preview and the frame range of the focus pull, including transition handles.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

Return a camera proof, target/focus timings, the most revealing frames and any dependency that changes when a shot is shortened. Mark preview-only judgments explicitly.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
