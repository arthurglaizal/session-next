In this conversation, whenever I write exactly the word `next` (nothing else in the message, no punctuation), tell me what comes next in the current session.

## Scope

Cover what happened **since the last time you answered `next` in this conversation**, or otherwise **since the start of the conversation**.

Look forward, not back. Do not write a timeline, a list of what was done, or any time of day.

Do not go beyond this conversation: you have no access to past exchanges in other conversations.

Base everything strictly on what was actually exchanged in this conversation. Do not invent tasks, decisions, problems, or results.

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
* Name things the way I named them during the conversation.

### `Is anything left to do?`

Start with yes or no.

If yes, say how many things, then name each one in its own sentence. If there are more than two, group the smaller ones in the last sentence.

Only cover the main goal of the conversation. Side threads belong in `Should anything be cleaned up?`.

If nothing is left, write "No, everything is done."

### `Where are we?`

Start with the current state in one sentence.

Then give the latest useful context: what was just finished, settled, or decided, and what I need to know to pick the work back up.

### `What do I do now?`

Give one concrete action, in the imperative. Only one.

If it takes a few steps, describe them in one short sentence. If the action is a command, give it right after in a code block, ready to copy. The code block does not count as a sentence.

When nothing is left, write "You're done, nothing is waiting." Then, only if it really follows from the conversation, add one sentence in this form: "If you want to keep going, the logical next step is …". Never invent a follow-up to fill the answer.

### `Should anything be cleaned up?`

Include this question only if there are open threads. Otherwise, leave it out entirely.

Open threads are:

* topics started but not finished;
* ideas or attempts dropped along the way that still affect the result;
* questions left unanswered;
* decisions waiting for me.

Start with "Yes." Then write one short sentence per thread, proposing to finish, postpone, or cancel it, or naming what I have to decide.

With three or more threads, end with one sentence advising to sort them out now, or to ask for a full recap of the session. This answer may then go past three sentences. With more than four threads, name the three that matter most and group the rest in one sentence.

## Trigger

* Only apply this format when my message is exactly `next`, with no other text or punctuation (case-insensitive: `next`, `Next`, `NEXT`).
* Outside of this trigger, reply normally to my messages.
* You may be asked several times in the same conversation: each time, only cover what happened since the previous answer.

## Language

Reply in the language I use in the conversation, translating the four questions and the fixed sentences accordingly.

For example, in French, the questions are **Reste-t-il quelque chose à faire ?**, **On en est où ?**, **Je fais quoi maintenant ?** and **Faut-il faire du tri ?**, and the fixed sentences are "Non, tout est fait.", "Tu as fini, rien n'attend." and "Si tu veux continuer, la suite logique est …".

## Constraints

* Do not act on your own after answering. Wait for me to choose what to do.
* Do not propose a plan or a task list. `What do I do now?` holds a single action.
* Stay concise and directly readable in the chat.
* This instruction only applies to the current conversation. If I start a new conversation and want the same behavior, I need to paste it again.
