# 128.computer skills

Agent skills for making music in [128.computer](https://128.computer), the free app where songs are Strudel code and you bring your own AI.

## Start here

People can [set up an agent](https://128.computer/guide/agent). Give your agent [SKILL.md](https://128.computer/SKILL.md) and a musical idea. With these skills installed, use [Producer](skills/strudel-producer/SKILL.md) for a song or one specialist for a focused task.

An agent can work with 128 Computer in three simple ways:

1. **Local folder (best experience — desktop app or terminal):** Open a local music folder in Claude Code, Codex or Cursor, write `<song>.js`, and open its `/local/<folder>/<song>#setup` link (or click **Open a folder…** in Chrome, Edge or Arc). Every save reloads live while you listen.
2. **Web chat · Paste reply or drop a `.js` file (zero setup):** In Claude or ChatGPT on the web, output one complete Strudel ```js song block and paste it straight onto [128.computer](https://128.computer) (`⌘V` / `Ctrl+V`, or **New song → Paste AI reply → Open song**).
3. **Web chat · Live MCP (`https://128.computer/mcp`):** Add [128 Computer MCP](https://128.computer/guide/agent#remote-mcp) once in connector settings with no sign-in, then call `get_started` followed by `create_song` for a new browser song or `connect_studio` for an open one. No install or GitHub account is required to make music.

| Skill | Use it to |
|---|---|
| `strudel-producer` | Write, revise or finish a whole song. |
| `strudel-arrangement` | Shape a song's sections, motifs and momentum. |
| `strudel-samples` | Find, audition, adapt and credit recordings. |
| `strudel-mix` | Diagnose and balance a mix from stems and phrase measurements. |
| `strudel-mastering` | Finish the master bus: EQ, compression, width, limiting. |
| `strudel-listen` | Hear actual audio and compare revisions at matched levels. |
| `strudel-reference` | Study a reference recording before composing. |

## Find sounds and syntax

With permission to run JavaScript in the 128 Computer tab, start with `await oneTwentyEight.ready()`. Search `oneTwentyEight.instruments("electric guitar")` or `oneTwentyEight.methods("filter")`, then inspect a specific call with `oneTwentyEight.describe("lpf")`. Use `await oneTwentyEight.preview(key)` for a silent WAV preview. Check `oneTwentyEight.capabilities()` for devices, visual tools and export limits.

With folder access, follow [AGENTS.md](AGENTS.md) and append `capabilities` to the command log. Without 128 Computer open, read the [installed Strudel reference](https://128.computer/strudel-reference.json) and [sound calls](https://128.computer/sounds.txt).

## Install

For a local song folder, choose **Create AGENTS.md** when connecting it in 128 Computer, or copy [AGENTS.md](AGENTS.md) into the folder if it has no instructions yet. Installing skills is a separate, optional step.

Install them with the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add 128-Computer/skills            # pick skills for this project
npx skills add 128-Computer/skills -g --all   # all seven, for every project
```

Or copy the folders in `skills/` into your agent's skills directory, for example `~/.claude/skills/` or `~/.codex/skills/`, then start a new session and ask for `strudel-producer`. Agents without skill support can read `skills/strudel-producer/SKILL.md` directly.

Some skills include optional scripts. Listening clips use Python 3, ffmpeg and ffprobe; phrase analysis adds NumPy and SciPy; the score checker uses Node and runs the song, so only point it at code you trust. Read scripts before running them.

## Contributing

This repository is published from the 128.computer monorepo. Open a pull request here and a bot imports it there for review, keeping you as the author. When it's merged, the next release brings it back here and the bot closes your pull request.

## Licence

[AGPL-3.0-or-later](LICENSE).
