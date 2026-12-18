<p align="center">
  <img src="public/session-next.gif" alt="Session Next demo: after a long session with many chats, you send /session-next and get four short answers telling you what to do next" width="960">
</p>

# Session Next

> **Next move clear.**

Session Next is a minimal reusable command that tells you what comes next in the current work session: what is left to do, where things stand, the one action to take now, and the loose ends worth sorting out.

It works in Claude Code, in Codex, in other AI coding assistants, and in regular AI chats.

## Why?

At the end of an AI coding session, the hard question is rarely "what did we do?". It is "what now?". Something is half tested, a file is not committed, a server is still running, a decision is waiting for you.

Session Next reads back the current conversation, checks the real state when it can, and answers four short questions. You know at once whether you are done, and if not, what single thing to do next.

## Good for

Session Next is useful when you want to:

* Know whether anything is left before you close the session.
* Get one clear next action instead of a long plan.
* Spot loose ends: unfinished topics, abandoned attempts, pending decisions, running servers.
* Pick the work back up after a break without rereading everything.

## How to use it

Once installed, trigger it with the form native to your tool:

| Where | Trigger |
| --- | --- |
| Claude Code | `/session-next` |
| Codex | `$session-next` |
| Other AI coding assistants | the form created at install time |
| Regular AI chat | paste the chat version, then write `next` |

## What Session Next produces

Session Next covers the work done since the last Session Next answer in the conversation, or otherwise since the start of the conversation. It looks forward: no timeline, no list of what was done, no timestamps.

It answers four questions, always in the same order:

* **Is anything left to do?** Yes or no, then what is left.
* **Where are we?** The current state and the latest useful context.
* **What do I do now?** One concrete action, with a ready-to-copy command when it is one. When everything is finished: "You're done, nothing is waiting.", plus a logical follow-up only if it really comes out of the session.
* **Should anything be cleaned up?** Only when there are open threads. For each one, it suggests to finish, postpone, or cancel it. With three or more, it advises a cleanup, or a full recap with [Session Recap](https://github.com/arthurglaizal/session-recap).

The answers are short: one idea per sentence, three sentences at most per question, and each answer starts with yes, no, or the main information.

## Example output

Here is a realistic example generated while improving the filters in a web dashboard, with work still left: [Dashboard filters, work left](examples/dashboard-filters-session-next.md).

```md
**Is anything left to do?**
Yes, two things. The CSV export is not tested. The four modified files are not committed to git yet.

**Where are we?**
The dashboard filters are almost done. The date filter works and the time zone bug is fixed. The CSV export was written at the end of the session.

**What do I do now?**
Test the CSV export. Launch the app, filter on "Last 30 days" and export a file.

**Should anything be cleaned up?**
Yes. The header is half redone, I suggest canceling those changes. The dev server is still running, you can stop it. You still need to decide whether to deploy to Vercel. With three open threads, sort them out now, or run `/session-recap` for a full analysis.
```

And the same project once everything is finished: [Dashboard filters, all done](examples/dashboard-filters-session-next-done.md).

## How is this different from Session Recap?

[Session Recap](https://github.com/arthurglaizal/session-recap) looks back: a summary, a timeline with times, a project status table, and a next step. It is the full account of a session.

Session Next looks forward. It skips the history and answers only what you need to decide your next move. Use Session Next many times during a session, and Session Recap when you want the full picture.

## Limitations

Session Next does not modify any project file and does not act on its own. It suggests; you decide.

To make sure "nothing is left" is true, it may run a few quick read-only checks, such as `git status`. It never commits, stops, or deletes anything. If it cannot check something, it does not claim everything is clean.

The answer is based solely on the context available in the current conversation. It has no knowledge of past sessions that are not part of that context.

## FAQ

**Does it carry over to a new conversation or chat?**
No. Everything is scoped to the current conversation, from its start or from the last Session Next answer inside it. A new chat starts from zero.

**Can I ask for it several times in the same session?**
Yes. Each answer covers what happened since the previous one, so you can use it as often as you like.

**Will it do the next action for me?**
No. It names one action and stops. Ask for it in your next message if you want the assistant to do it.

**Will it clean up the open threads?**
No. It suggests to finish, postpone, or cancel each one, and waits for your decision.

**Why is the cleanup question sometimes missing?**
It only appears when there are open threads. No loose ends, no question.

**What if part of the conversation was compacted or dropped from context (e.g. with `/compact`)?**
Session Next can only work from what is actually present in the current context. Earlier parts that were compacted or dropped can't be reflected.

**What language is the answer in?**
The language you're using in the conversation; the four questions are translated accordingly.

## Install in Claude Code

### Method 1: let Claude Code install it

Paste this prompt in a Claude Code session:

[install-session-next-for-claude-code.md](prompts-for-installation/install-session-next-for-claude-code.md)

Claude Code asks whether to install it globally or in this project only, checks which format and location your version expects today, shows you the resolved path, then creates the files. Prefer the global install: Session Next is a way of working, not project-specific content, so it is worth having in every session.

Then use it with:

```txt
/session-next
```

### Method 2: manual

Clone this repository, enter it, then link the skill into your personal skills folder:

```sh
git clone https://github.com/arthurglaizal/session-next.git
cd session-next
mkdir -p "$HOME/.claude/skills"
ln -s "$PWD/.claude/skills/session-next" "$HOME/.claude/skills/session-next"
```

For a project-only install, copy the [`.claude/skills/session-next`](.claude/skills/session-next) folder into your project's `.claude/skills/` folder instead.

Claude Code watches these folders and picks the change up without a restart. Only if the top-level skills folder did not exist when your session started do you need to restart Claude Code.

## Install and use in Codex

Session Next ships as a native Codex skill in [`.agents/skills/session-next`](.agents/skills/session-next).

### Method 1: let Codex install it

Paste this prompt in a Codex session:

[install-session-next-for-codex.md](prompts-for-installation/install-session-next-for-codex.md)

Codex asks whether to install the skill globally or in the current project only, checks which format and location your version expects today, shows you the resolved path, then creates the files. The global install is recommended so Session Next is available in every project.

Restart Codex or open a new chat, then invoke the skill:

```txt
$session-next
```

Codex reserves root slash commands and does not support a custom `/session-next` alias. `$session-next` is the native reusable form and works across projects.

### Method 2: manual

Clone this repository, then link the skill into your user-level skills folder:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/.agents/skills/session-next" "$HOME/.agents/skills/session-next"
```

Codex also discovers user skills under `~/.codex/skills`, but that location is kept only for backward compatibility.

For a project-only install, `.agents/skills/session-next` is already picked up when you work inside this repository.

## Using with other AI assistants

This repo is designed primarily for Claude Code and Codex. The same behavior can be reproduced with other AI assistants using the instructions in:

[install-session-next-for-any-ai.md](prompts-for-installation/install-session-next-for-any-ai.md)

Paste these instructions into the target assistant to let it recreate the Session Next behavior in its own supported format. If the assistant supports a user-level location, it asks whether to install Session Next globally or in the current project only.

## Use in a regular AI chat (ChatGPT, Claude, Gemini...)

If you just want to use Session Next in a regular chat, without installing it in a project or a coding tool, paste this version into a conversation:

[session-next-ai-chat-version.md](prompts-for-ai-chat/session-next-ai-chat-version.md)

Once pasted, write exactly `next` at any point in the conversation to know what comes next. You can ask for it several times: each answer only covers what happened since the previous one.

This instruction only applies to the current conversation. If you open a new conversation, paste it again.

## Repository structure

```txt
session-next/
├── README.md
├── LICENSE
├── .gitignore
├── .agents/
│   └── skills/
│       └── session-next/
│           ├── SKILL.md
│           └── agents/
│               └── openai.yaml
├── .claude/
│   └── skills/
│       └── session-next/
│           └── SKILL.md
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
    └── session-next.gif   (coming soon)
```

## More AI workflow commands

Small, portable commands for Claude Code, Codex, and any AI assistant.

| Command | What it does |
| --- | --- |
| [Session Recap](https://github.com/arthurglaizal/session-recap) | Recaps the current session: summary, timeline, status, and next step. |
| [WaitGo](https://github.com/arthurglaizal/wait-go) | Batches your instructions, then executes only when you say go. |
| [AI Handoff](https://github.com/arthurglaizal/ai-handoff) | Packages the current context so another AI can continue the work. |
| [Noob](https://github.com/arthurglaizal/noob) | Rewrites the last AI answer in simple, concise language. |
| [Ask Mode](https://github.com/arthurglaizal/ask-mode) | Lets you question your codebase without the assistant changing anything. |
| [FYI](https://github.com/arthurglaizal/fyi) | Gives your assistant context without giving it a task. |
| [Lazy](https://github.com/arthurglaizal/lazy) | Does what the assistant just suggested, instead of explaining it. |

## Support
If you find my work useful, you can [buy me a coffee](https://ko-fi.com/arturo_ux) ☕️

## License

MIT — see [LICENSE](LICENSE).
