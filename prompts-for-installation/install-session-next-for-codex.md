Install a reusable **Session Next** skill in Codex.

Goal: make a `session-next` skill available in Codex, so that on demand you tell me what comes next in the current work session (what is left to do, where things stand, the one action to take now, and any loose ends to sort out), based only on what actually happened since the last Session Next answer or since the start of the conversation.

**Important — do not rely on memory for paths or file formats.** Codex changes its skill folders, file layout, and metadata over time, and some locations that used to be recommended are now kept only for backward compatibility. Everything about *where* and *how* to install must be resolved now, from the official documentation and from my machine, not from what you already believe to be true. Treat any path you remember as a hypothesis to verify, never as a fact.

Follow the steps below in order.

## Step 1 — Ask me where to install it

Ask me one question and stop:

* **Personal / global (recommended)**: available in all my Codex sessions, in every project. Session Next is a way of working, not project-specific content.
* **Project only**: stored inside this repository, versioned with it and shared with my team.

Wait for my answer. Do not create, move, download, or write anything before I reply.

## Step 2 — Determine the current, official format and location

Once I have answered, and before writing anything:

1. Consult the current official Codex documentation about skills — the file layout expected today, the required front matter, any companion metadata file, and the directories Codex discovers skills from for each scope (personal/user, repository/project, and any other). Note explicitly which locations are current and which are only kept for backward compatibility.
2. Inspect my local environment: which Codex version is installed, which of the documented directories already exist on this machine, whether a `CODEX_HOME` or equivalent variable redirects them, and whether Codex now provides a built-in skill or helper that creates a skill for me. If such a helper exists and is the recommended path, prefer it.
3. From those two sources combined, decide:
   * the **modern recommended skill format**, including every file it requires;
   * the **exact location** matching the scope I chose — the current one, never a deprecated one.

If the documentation and my installed version disagree, prefer what my installed version actually supports, and tell me about the difference in one sentence.

If you cannot confirm something from the official documentation, say so plainly instead of guessing.

## Step 3 — Show me the resolved path before writing anything

Print, in a few lines:

* the format you selected and why it is the current recommended one;
* the exact, fully expanded path of every file you are about to create;
* whether that path is outside this workspace, and if so, that the default sandbox does not allow writing there and that it will require my approval.

Then wait for my confirmation before creating anything.

## Step 4 — Check whether it is already installed

Before writing, check the resolved location — and any deprecated location you identified in step 2 — for an existing installation, including the case where it is a symbolic link, whether that link is valid or broken (pointing at something that no longer exists).

* If nothing is there, continue.
* If a valid symbolic link already points at a working Session Next installation, such as a local clone of the Session Next repository, do not touch it: tell me it is already installed and stop.
* If a broken symbolic link is there, tell me, and ask whether to replace it.
* If real files are already there, **do not overwrite them**. Show me what differs between the existing content and the content below, then ask me whether to replace, keep, or merge.
* If you find an installation only in a deprecated location, tell me, and ask whether to install in the current location and leave the old one alone.

## Step 5 — Create the files

Create only what the current format actually requires: the skill file itself, plus any metadata or companion file the format defines today. Create the containing folders if they do not exist.

The behavior below is the content of the skill, and must be preserved exactly:

````md
---
name: session-next
description: Tell the user what comes next in the current work session — what is left to do, where things stand, the one action to take now, and any loose ends to sort out — scoped to what happened since the last session-next or since the start of the conversation. Use when the user explicitly invokes `$session-next`, or asks what is left and what to do next.
---

# Session Next

Tell the user what comes next in the current work session.

## Scope

Cover the work done **since the last answer produced by this skill in this conversation**, or otherwise **since the start of the conversation**.

Look forward, not back. Do not write a timeline, a list of what was done, or any time of day.

Base everything strictly on what is actually available in the conversation. Do not invent tasks, decisions, problems, or results.

## Light check of the real state

Before answering, you may run a few quick read-only checks, so that "nothing is left" is actually true. For example:

* `git status`, to see files that are modified but not committed;
* the background tasks or servers started during this session, if your environment lists them.

Never modify, commit, stop, or delete anything during this check. If a check is not possible, do not claim that everything is clean.

## Output format

Answer with exactly these four questions, in this order. Write each question in **bold** on its own line, followed by its answer as a short paragraph:

1. **Is anything left to do?**
2. **Where are we?**
3. **What do I do now?**
4. **Should anything be cleaned up?** (only when there are open threads, see below)

Do not number the questions in the output. Use no emoji, no heading, and no other section. Do not write any sentence before the first question or after the last answer.

### Writing rules

* Short sentences, one idea per sentence.
* No long sentences chained with colons or semicolons.
* Each answer starts with yes, no, or the main information.
* Three sentences maximum per answer. A bare "Yes." at the start does not count.
* Each item appears in only one answer. Do not repeat it elsewhere.
* Name things the way the user named them during the session.

### `Is anything left to do?`

Start with yes or no.

If yes, say how many things, then name each one in its own sentence. If there are more than two, group the smaller ones in the last sentence.

Only cover the main goal of the session: unfinished steps, untested changes, and the uncommitted work of that goal. Side threads belong in `Should anything be cleaned up?`.

If nothing is left, write "No, everything is done."

### `Where are we?`

Start with the current state in one sentence.

Then give the latest useful context: what was just finished, fixed, or decided, and what the user needs to know to pick the work back up.

### `What do I do now?`

Give one concrete action, in the imperative. Only one.

If it takes a few steps, describe them in one short sentence. If the action is a command, give it right after in a code block, ready to copy. The code block does not count as a sentence.

When nothing is left, write "You're done, nothing is waiting." Then, only if it really follows from the session, add one sentence in this form: "If you want to keep going, the logical next step is …". Never invent a follow-up to fill the answer.

### `Should anything be cleaned up?`

Include this question only if there are open threads. Otherwise, leave it out entirely.

Open threads are:

* topics started but not finished;
* abandoned attempts whose changes are still in place;
* questions left unanswered;
* decisions waiting for the user;
* uncommitted files not already covered in `Is anything left to do?`;
* servers or background processes still running.

Start with "Yes." Then write one short sentence per thread, proposing to finish, postpone, or cancel it, or naming what the user has to do (stop the server, decide on something).

With three or more threads, end with one sentence advising to sort them out now, or to run `$session-recap` for a full analysis. This answer may then go past three sentences. With more than four threads, name the three that matter most and group the rest in one sentence.

## Language

Reply in the language the user is using in the conversation, translating the four questions and the fixed sentences accordingly.

For example, in French, the questions are **Reste-t-il quelque chose à faire ?**, **On en est où ?**, **Je fais quoi maintenant ?** and **Faut-il faire du tri ?**, and the fixed sentences are "Non, tout est fait.", "Tu as fini, rien n'attend." and "Si tu veux continuer, la suite logique est …".

## Constraints

* Do not act. This skill only answers. Do not run the suggested action, and do not clean up, commit, stop, or delete anything without the user's explicit agreement.
* The only actions allowed are the read-only checks described above.
* Do not propose a plan or a task list. `What do I do now?` holds a single action.
* Stay concise and directly readable in the terminal.
````

Session Next is meant to run only when I ask for it, never on its own initiative. If the current format supports a companion metadata file for the display name and invocation policy, create it with this intent:

```yaml
interface:
  display_name: "Session Next"
  short_description: "Say what is left, where things stand, and the one next move."
  default_prompt: "Use $session-next to tell me what is left and what to do now."
policy:
  allow_implicit_invocation: false
```

Adapting the packaging is allowed; changing the behavior is not:

* If the current front matter or metadata schema expects different field names, or requires additional fields, adapt the keys and file names to match — keep the values and the intent identical.
* If the current explicit invocation syntax is not `$session-next`, update the mentions of it in the description and in the metadata so they match reality. Change nothing else.
* Keep the name `session-next`, so that it stays recognizable.

**Do not create any older, superseded format by default** — no deprecated skill directory, and no legacy custom-prompt file. If I explicitly ask for backward compatibility, you may add it afterwards, but only after confirming from the official documentation that the older mechanism is still supported by my version, and only as a clearly labelled optional extra. If it is no longer supported, tell me instead of creating it.

## Step 6 — Validate and report

Check that the installation is actually picked up: confirm the files exist where you said, that the front matter and any metadata parse correctly, and — if Codex offers a way to list available skills — that `session-next` now appears in it.

Then tell me, in a few lines:

* the exact files created, and whether the install is personal/global or project-scoped;
* how to trigger Session Next, with the exact syntax my version expects;
* whether I need to restart Codex or start a new conversation for the skill to be detected;
* anything you could not confirm from the official documentation.

## Constraints

* Do not modify any other file in this project.
* Do not rename or delete existing skills or prompts.
* Do not add dependencies.
* Do not change my Codex configuration unless the current format strictly requires it — and if it does, tell me before doing it.
* Keep the created files simple and readable.
