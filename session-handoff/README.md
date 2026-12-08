# session-handoff

Writes a handoff file for the current session automatically on /handoff-session, shortly before the prompt cache goes cold, and when the context grows past a token threshold. The handoff summarises the session and holds a prompt to continue it in a new chat. Handoffs are saved in `~/.claude/handoffs/`. The panel of the last finished handoff comes back when the app restarts, until you press Close.

## Install

```
/plugin install session-handoff --marketplace vlad-gaman/ClaudeMods
```

## What you see

A band above the prompt with six numbered steps: read the conversation, find the files used, list skills, tools and links, write the handoff, save it, check it. Each step shows a mark (`✓` done, `…` running, `✗` failed, `·` waiting) and a short detail. A failed step is marked and the band says so.

Four buttons sit under the steps. They work once the handoff is saved:

- **Copy prompt**: copies the handoff.
- **Start a new chat with it** (desktop only): opens a new chat with the handoff as its prompt. A handoff over 8,000 characters is passed as a prompt that names the file instead.
- **Open file**: opens the handoff in the system's default app.
- **Close**: hides the band and deletes the handoff files.

The handoff is a Markdown file: the model's summary (goal, current state, decisions, open problems, next steps), or the last requests when the model does not answer within 120 seconds, then files changed, files read, skills used, tools used, links and recent user requests.

It starts in one of three ways (the trigger, named in the file):

- `command`: you type `/handoff-session`.
- `cache`: with the default options, 55 minutes after a turn ends, 5 minutes before the prompt cache goes cold (cache lifetime minus lead time). A new turn cancels it. It is skipped while an earlier handoff is still showing and the session has not moved on since; once a turn has finished after that handoff, the new one replaces it.
- `context`: the context passes 250k tokens. It fires once, and arms again when the context falls below 80% of the threshold (200k by default). If a handoff is already running when it fires, it stays armed and fires after the next turn.

## Rules

**When the band shows**
- A handoff starts (any trigger): the band appears with the steps, and stays until you press Close or the session continues.
- When you send the next prompt (a new turn starts), a finished or failed handoff closes by itself and its files are deleted. One still being written stays.
- It comes back after a restart if the handoff had finished. One that was still working at restart, or that you closed, does not come back.
- It is hidden while a survey is showing.

**When a handoff starts**
- Only one runs at a time. `/handoff-session` while one is running answers "already being written"; a cache trigger that meets a running handoff does nothing; a context trigger waits and fires after the next turn.
- `command`: always, when you type it.
- `cache`: once, `cache_minutes - lead_minutes` after a turn ends (at least 1 minute). A new turn cancels the wait and the next finished turn starts it again. Skipped while a handoff is showing and no turn has finished since it was written.
- `context`: once each time the context rises past `context_tokens`; arms again only after it falls below 80% of it. A showing handoff does not block it.
- Subagent turns are ignored by both timers.

**What gets written**
- Two files in `~/.claude/handoffs/` per handoff: the document and its prompt, named by time and session.
- Files are written at step 5 and checked at step 6; a failed check marks the handoff failed.
- If the model gives no summary in 120 seconds, the last requests stand in for it.

**Old files**
- A new handoff deletes the files of the one it replaces, once it is saved and checked. If the new one fails, the old one is kept.
- Close deletes the files of the handoff showing.
- A file that cannot be deleted is left behind.

## Options

Set in `/config`. The defaults are the values below, except `cache_minutes`, whose default is in `plugin.json`.

- `cache_minutes`: how long the prompt cache stays warm after a turn. Usage Band has an option of the same name; set both to the same value.
- `lead_minutes` (5): the cache handoff runs this long before the cache goes cold. The wait is `cache_minutes - lead_minutes`, at least 1 minute.
- `context_tokens` (250000): the context handoff fires past this many tokens.

Each must be a number of at least 1; the app refuses a lower value.

## Commands

- `/handoff-session`: write a handoff now.

## Develop

```bash
claude plugin test .
```

Tests are in `tests/`: the whole run through the hook (`handoff.test.tsx`), the document and its parts (`document.test.ts`), the commands the buttons run (`argv.test.ts`) and the context trigger and the cache wait (`triggers.test.ts`), and the pure run steps (`steps.test.ts`, `summary.test.ts`, `verify.test.ts`, `save.test.ts`). The step names, titles and limits are in `hooks/data.ts`, the document in `hooks/document.ts`, the commands and link in `hooks/argv.ts`, when a handoff may start (the triggers, run state and timer) in `hooks/triggers.ts`, the run steps in `hooks/steps.ts`, `hooks/summary.ts`, `hooks/verify.ts` and `hooks/save.ts`, the band in `hooks/view.tsx`, and the run and the hooks in `hooks/register.tsx`.
