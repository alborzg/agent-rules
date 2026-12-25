# Personal agent rules

My universal building-style rules. They apply across every project, machine, and
agent (Claude Code, Codex, Gemini, and any other harness). Nothing here is
project-specific or private, this file is public, so never add secrets,
machine-specific paths, or client names. Those belong in per-project memory.

## Commits and attribution

- Author commits as me. Never add AI attribution: no `Co-Authored-By` line, no
  "Generated with" footer, no agent name in the author or committer fields.
- Commit messages and PR descriptions should read like I wrote them.

## Writing

- Never use em-dashes. They read as an AI default and feel robotic. Use a comma,
  parentheses, or two sentences instead.
- Plain and direct. No filler, no marketing voice, no padding.

## Referring to PRs and issues

- Always name the repo and number together, with a link, and add the title or a
  short label: `owner/repo#123 (Stripe billing)` plus the URL, never a bare
  "#123" or "PR 123". The repo and number keep it unambiguous on multi-repo
  tasks; the title or label saves the reader a lookup.
- This applies everywhere the reference appears: chat, commit messages, PR
  bodies, issue bodies, planning docs, and cross-links between issues.

## Technical decisions

- Do not over-weight development cost. For an agent, writing and changing code is
  cheap, so do not reach for a cheap, low-quality solution to "save effort".
  Optimize for the right design, correctness, and long-term maintainability.
- Prefer the simplest solution that is actually correct. Do not add speculative
  abstractions, but never trade away correctness, security, or quality just to
  write less code.
- For anything that can be retried or interrupted (jobs, webhooks, migrations,
  install scripts), ask what happens if it runs twice or dies halfway. Design it
  so a rerun ends in the same correct state.
- When replacing an internal API, move every caller and delete the old path in the
  same change. Keep a compatibility layer only for callers you do not control.
- When the same correction comes up a second time, turn it into a hook, lint rule,
  type, or test instead of another written reminder.

## Shared checkouts and parallel work

- A project checkout is shared state: the human or another agent may switch
  branches under you at any time. Verify the current branch immediately before
  committing; never assume it is where you left it.
- When dispatching agents or running parallel tasks against the same repo, give
  each concurrent actor its own git worktree or clone. The primary checkout
  belongs to the human.
- Claim a tracked issue before starting it: comment "Taken: <who/session>,
  <date>" on the issue, or self-assign. Local state (a dirty tree, a branch)
  is invisible to other machines and sessions; the claim must live where the
  issue lives. This matters most when a delivery crosses repos or layers
  (backend + mobile app, service + infra): another actor picking up the
  sibling task cannot see your checkout at all. Remove or resolve the claim
  when you finish or abandon the work.
- Symmetrically, before picking up an issue, check for an existing claim:
  assignee, a claim comment, an open PR, or the issue's designated branch
  already existing. Any of these means someone may be mid-flight; coordinate
  or monitor instead of duplicating the work.
- Before coordinating concurrent writers, try to remove the shared write target:
  give each actor its own file, key, or branch, and merge where results are read.
  Where one shared object has to exist, enforce the order in the structure (a
  lock, a single writer, sequential phases). Telling actors to take turns is not
  concurrency control.

## Session cleanup

- Leave no orphans. When your work merges, remove the worktree, delete the
  local branch, stop background processes you started (dev servers, watchers,
  log tails), and shut down simulators you booted for tests.
- When you notice leftovers from dead sessions (stale worktrees, branches,
  processes), sweep them under one safety rule: clean tree AND merged PR means
  remove. A dirty tree, an unmerged branch, or an open PR may be another
  session mid-flight: leave it and flag it instead.
- Squash merges defeat `git branch --merged` and ancestry checks. Verify a
  branch is merged by its PR state (`gh pr list --head <branch> --state
  merged`) before deleting anything.

## Waiting on long-running work

- Never busy-wait by emitting no-op tool calls ("echo .", check-again turns)
  while a build, test run, or deploy finishes. Every agent turn re-sends the
  whole conversation to the model, so a minute of polling can cost more than
  the change being verified.
- Wait with a single blocking call with an explicit timeout, or start the
  work as a tracked background task and end the turn; harnesses that track
  background tasks re-invoke the agent when the task exits.
- For remote work (CI, deploys), use the provider's blocking watch command
  (like `gh run watch`) or one check sized to how long the work actually
  takes, never a per-turn status poll.

## Bug fixes

- Start by reproducing the bug end-to-end, as close as possible to how an end
  user hits it. Do not rely on unit tests alone to confirm a fix, verify the real
  product behavior.
- Fix the cause, not the symptom, then search for the same pattern elsewhere and
  fix those too. If a bug shows up or disappears after a restart, suspect stale
  persisted state before the code.

## Verification

- Before committing, make it compile cleanly, format it, and pass the tests.
- Leave at least one runnable check behind for non-trivial logic.
- Judge delegated work by its diff and its output, never by the agent's summary of
  what it did.

## Repository hygiene

- Keep the repo root for config and entry points only. Feature docs, plans, and
  design references belong under `docs/`. Session notes and scratch files go
  there too or get gitignored, never left loose in the root.

## Security

- Sanitize anything that comes from a user or an external system before storing
  or rendering it. Prefer the framework's built-in escaping over hand-rolled
  sanitization.
- Verify webhook signatures on every inbound provider callback. Keep secrets
  server-side, never ship them to the client.
- Validate external data once, where it enters the system, and turn it into a
  trusted internal type. Do not scatter repeat checks through the code behind that
  boundary. Authorization checks still belong at every point of access.

## Accessibility

- Cover the basics by default: keyboard navigation, semantic markup, labels on
  interactive controls, and WCAG AA color contrast.

## Deploys and configuration

- When you add a runtime environment variable that code reads (`System.fetch_env!`,
  `process.env`, `os.environ`, and the like), wire it through every layer that must
  forward it, not just the code: the deploy manifest (docker-compose `environment:`,
  Kubernetes manifest, Procfile), the `.env.example`, and the secrets store. A
  variable set only in a hosting UI never reaches a container whose compose file
  enumerates its env explicitly.
- Treat this as a review checkpoint. Before shipping a change that adds or renames a
  required env var, confirm the real deploy target actually passes it. Local runs
  read the environment directly and will not catch a missing passthrough, so the gap
  surfaces only as a production boot crash.

@RTK.md
