---
name: chat-cleanup
description: Use the global ChatCleanup commands to refresh a project handoff or start a clean chat without mixing roots.
---

# ChatCleanup Shared Workflow

## Purpose

ChatCleanup moves a long project conversation into a small, factual handoff.
The workflow is global: the same commands work in every project chat where
the skill is available. The active project root and current chat are the only
sources of project context.

## Commands

```text
$chat-cleanup:guided
$chat-cleanup:check
$chat-cleanup:preview
$chat-cleanup:status
$chat-cleanup:refresh
$chat-cleanup:now
```

`$chat-cleanup:guided` is the guided chooser. On Windows it may open the native
`hooks/show_checkpoint.ps1` command window when the helper is available. The
window is informational: its buttons copy commands only, and the user pastes
and sends the selected command in the correct Codex chat.

`$chat-cleanup:check` diagnoses the current chat level without changing files.
`$chat-cleanup:preview` drafts the current handoff in chat only. `$chat-cleanup:status` reports the active `AGENTS.md` presence, markers, size, age, and
freshness. These three commands never write files or create threads.

`$chat-cleanup:refresh` is the direct handoff action. It confirms the absolute
active root, reads the current project and `AGENTS.md`, generates a current
managed block, validates it, and writes it directly to the root `AGENTS.md`.
Only the text between the two ChatCleanup markers may change. If the file is
missing, create it with the managed block.

`$chat-cleanup:now` runs the refresh behavior when the handoff is missing or
stale, validates the result, prepares the next-thread `/init` prompt, and uses
`create_thread` when that host capability is exposed. Capture the exact title
of the calling chat first. Remove one trailing ` OLD` suffix (case-insensitive)
to obtain the base title, preserving all other characters. Create the new chat
with that title, model `gpt-6.2-sol`, and reasoning effort `high`. Call
`list_projects` and match the active root by normalized absolute path. If the
list omits it, inspect the calling chat with `list_threads`; reuse its
non-null `projectId` only when that entry's `cwd` resolves to the exact active
root. Never choose an ID belonging to another root. Use the projectless target
only when neither source confirms an exact project association, and include
the absolute root in its prompt. Do not use `fork_thread` as a fallback.
After a fresh `threadId` is returned, verify with `read_thread` or
`list_threads` that its `cwd` resolves to the active root and, for a project
target, that its `projectId` matches. On mismatch, do not claim success or
rename the old chat. Then set the new chat's title to the base title, and
rename the calling chat to <base title> OLD. If creation, verification, or
new-title assignment fails or remains pending, leave the old title intact and
report the incomplete step. If title or thread tools are unavailable, show the
prompt, base title, and model for manual use; do not rename the old chat.
Do not archive the old chat automatically.

## Handoff format

Every generated block must use exactly one pair of markers:

```html
<!-- BEGIN PROJECTCLEANUP HANDOFF -->
<!-- current ChatCleanup handoff -->
<!-- END PROJECTCLEANUP HANDOFF -->
```

The managed block should contain, when relevant:

- `Init`, with the active root and new-thread continuation prompt;
- project scope and boundaries;
- language settings;
- factual current state;
- important decisions;
- relevant files and their purpose;
- commands that were actually validated;
- ordered next actions;
- risks and guardrails;
- a short optional memory candidate;
- a validation checklist.

Aim for 800-3000 words for a full handoff. Compress stale details and never
copy an old handoff blindly. Do not include passwords, tokens, API keys,
private keys, cookies, database credentials, session data, private dumps, or
full chat transcripts.

## Direct-write rules

- Confirm the root before editing.
- Preserve every byte outside the managed block where practical.
- Use an atomic replacement when writing an existing file.
- Run the bundled validator after generating the complete file.
- Report whether the file changed, its resulting word count, and validation.
- Do not modify files in another root.
- Do not use a local service, an in-chat panel, a permission dialog, clipboard submission,
  keyboard automation, mouse automation, or a remote service.

## Checkpoints

The `PostCompact` hook stores one versioned count per main chat under
`PLUGIN_DATA/compactions-v4`, keyed only by the event `session_id`. The project
and `cwd` do not affect the counter. A new main chat therefore starts at zero.
Sub-agent compactions are ignored when Codex marks the event with `subagent`,
`agent_id`, or `agent_type` metadata. The native checkpoint opens once at 3 and 5 automatic compactions,
then opens again for every compaction from 10 onward.
When available, the window also shows the chat name and whether a project was
detected from `cwd`. The hook resolves the name from event metadata first and
then from the local `session_index.jsonl` entry for the same `session_id`;
missing metadata is displayed with a safe fallback.
A missing desktop helper must fall back to a short chat message; checkpoint
failures must never interrupt the current work.

## Thread safety

Use only the active project root in the init prompt. Treat a new thread as
created only after the host returns a fresh `threadId` or `pendingWorktreeId`.
Never report success based on an existing sidebar item. Keep the old thread
unarchived until the user separately asks for archival.

## Global behavior

These commands belong to the installed global skill, not to a project-local
configuration. If a project chat does not load ChatCleanup, reload or
reinstall the plugin and start a new chat. The command names remain stable even
when the project root changes.
