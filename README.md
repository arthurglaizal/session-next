<p align="center">
  <img src="public/session-next.gif" alt="Session Next demo: after a long session with many chats, you send /session-next and get four short answers telling you what to do next" width="960">
</p>

# Session Next

> **Next move clear.**

A portable command for Claude Code, Codex, other AI coding assistants, and regular AI chats.

Use it during or at the end of a work session to know, in a concise way, what is left and what to do next.

## How to use

| Where | Trigger |
| --- | --- |
| Claude Code | `/session-next` |
| Codex | `$session-next` |
| Other coding assistants | the form created at install time |
| Regular AI chat | paste the chat version once, then send `next` |

Use it as often as you like: each answer covers what happened since the previous one, or since the start of the conversation.

## What it answers

Four short questions, always in the same order:

- **Is anything left to do?** Yes or no, then what is left.
- **Where are we?** The current state, in a few words.
- **What do I do now?** One concrete action, with a ready-to-copy command when there is one. Or "You're done, nothing is waiting."
- **Should anything be cleaned up?** Only when there are open threads: finish, postpone, or cancel each one. With three or more, it suggests a cleanup or a full [Session Recap](https://github.com/arthurglaizal/session-recap).

Each answer is short and starts with the main information. Full examples: [work left](examples/dashboard-filters-session-next.md) · [all done](examples/dashboard-filters-session-next-done.md).

## Limitations

- It suggests, you decide. It never edits files, commits, stops, or deletes anything.
- It may run a few read-only checks, such as `git status`. If it cannot check something, it does not claim everything is clean.
- It only sees the current conversation. Parts dropped by `/compact` or from older chats are not taken into account.
- It answers in the language of the conversation.

## Install in Claude Code

Claude Code uses [`.claude/skills/session-next`](.claude/skills/session-next) and invokes it as `/session-next`.

### Assisted installation (recommended)

Paste [install-session-next-for-claude-code.md](prompts-for-installation/install-session-next-for-claude-code.md) into Claude Code. It checks the current documentation and your local setup before choosing a destination.

### Manual installation

Clone this repository, enter it, then link the skill into your personal skills folder:

```sh
mkdir -p "$HOME/.claude/skills"
ln -s "$PWD/.claude/skills/session-next" "$HOME/.claude/skills/session-next"
```

For a project-only install, copy `.claude/skills/session-next` into that project's `.claude/skills/` folder. Check the current [Claude Code skills documentation](https://code.claude.com/docs/en/skills) if these paths change.

## Install in Codex

The Codex skill is in [`.agents/skills/session-next`](.agents/skills/session-next) and is invoked as `$session-next`.

### Assisted installation (recommended)

Paste [install-session-next-for-codex.md](prompts-for-installation/install-session-next-for-codex.md) into Codex. It checks the current documentation and your local setup before choosing a destination.

### Manual installation

Clone this repository, enter it, then link the skill into your personal skills folder:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/.agents/skills/session-next" "$HOME/.agents/skills/session-next"
```

For a project-only install, copy `.agents/skills/session-next` into that project's `.agents/skills/` folder.

Codex uses `$session-next`, not a custom root slash command.

## Other AI assistants and regular chats

- For another coding assistant, paste [install-session-next-for-any-ai.md](prompts-for-installation/install-session-next-for-any-ai.md).
- For ChatGPT, Claude, Gemini, or another regular chat, paste [session-next-ai-chat-version.md](prompts-for-ai-chat/session-next-ai-chat-version.md) once, then send `next`. Paste it again in each new conversation.

## Repository structure

```txt
session-next/
├── README.md
├── LICENSE
├── .gitignore
├── .agents/skills/session-next/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── .claude/skills/session-next/SKILL.md
├── examples/
│   ├── dashboard-filters-session-next.md
│   └── dashboard-filters-session-next-done.md
├── prompts-for-installation/
│   ├── install-session-next-for-claude-code.md
│   ├── install-session-next-for-codex.md
│   └── install-session-next-for-any-ai.md
├── prompts-for-ai-chat/
│   └── session-next-ai-chat-version.md
└── public/
    ├── session-next.gif
    ├── session-next.mp4
    └── session-next.png
```

## Support

If you find my work useful, you can [buy me a coffee](https://ko-fi.com/arturo_ux) ☕️

## License

MIT — see [LICENSE](LICENSE).

---

<h3 align="center">Liked this one? There's a whole menu.</h3>
<p align="center">Tiny skills and mods for Claude Code, Codex and any AI chat, by arturo ux.</p>

<a href="https://github.com/arthurglaizal/arturo-ux-ai-skill-mods"><img src="https://raw.githubusercontent.com/arthurglaizal/arturo-ux-ai-skill-mods/main/assets/teaser-mosaic.png" alt="All arturo ux AI skills and mods" width="100%"></a>

<p align="center"><a href="https://github.com/arthurglaizal/arturo-ux-ai-skill-mods"><b>See all the skills and mods →</b></a></p>
