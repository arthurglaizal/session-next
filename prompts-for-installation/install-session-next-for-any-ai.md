Create a reusable AI assistant command, instruction file, skill, or equivalent setup in this project called **Session Next**.

Goal: install a reusable mode that tells me what comes next in the current work session (what is left to do, where things stand, the one action to take now, and any loose ends to sort out), based only on what actually happened since the last Session Next answer or since the start of the conversation.

First, inspect the project structure and determine the best supported location and format for this kind of reusable instruction in the current AI coding environment.

Then, if the current environment also supports a user-level location (available in every project, usually under the home directory), ask me where to install it:

* **Global (recommended)**: available in all my sessions, since Session Next is a way of working rather than project-specific content.
* **Project only**: versioned with this repository and shared with my team.

Wait for my answer before creating anything, and warn me if writing outside the project requires an approval or is blocked by a sandbox. If the environment supports only a project-level location, skip the question, install in the project, and tell me why.

Examples:

* a command file;
* a reusable prompt file;
* an instruction file;
* a skill file;
* a documented prompt in the project docs;
* any equivalent mechanism supported by the current AI tool.

Use the simplest and most native option for the current environment.

The reusable instruction must enforce this behavior:

````md
Tell the user what comes next in the current work session.

## Scope

Cover the work done **since the last answer produced by this instruction in this conversation**, or otherwise **since the start of the conversation**.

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

With three or more threads, end with one sentence advising to sort them out now, or to ask for a full session recap (for example with Session Recap). This answer may then go past three sentences. With more than four threads, name the three that matter most and group the rest in one sentence.

## Language

Reply in the language the user is using in the conversation, translating the four questions and the fixed sentences accordingly.

For example, in French, the questions are **Reste-t-il quelque chose à faire ?**, **On en est où ?**, **Je fais quoi maintenant ?** and **Faut-il faire du tri ?**, and the fixed sentences are "Non, tout est fait.", "Tu as fini, rien n'attend." and "Si tu veux continuer, la suite logique est …".

## Constraints

* Do not act. This instruction only answers. Do not run the suggested action, and do not clean up, commit, stop, or delete anything without the user's explicit agreement.
* The only actions allowed are the read-only checks described above.
* Do not propose a plan or a task list. `What do I do now?` holds a single action.
* Stay concise and directly readable in the current environment.
````

Constraints:

* Do not modify unrelated files.
* Do not add dependencies.
* Do not change project configuration unless it is strictly required for this AI environment to recognize the reusable instruction.
* Keep the setup simple and readable.
* Prefer a native command or instruction mechanism if the current AI coding tool supports one.
* If no native mechanism exists, create a clear Markdown prompt file in a relevant docs or prompts folder.
* Session Next must run only when I ask for it, never on the assistant's own initiative.

At the end, simply tell me:

* what file or instruction was created;
* where it was created, and whether the install is global or project-scoped;
* how to use Session Next with the current AI assistant;
* any limitation if the current tool does not support reusable commands directly.
