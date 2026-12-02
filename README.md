# dsh-super-agent

This repository is the test source the dsh-superagent deployment watches.

## Worker supervision (product patch)

The deployment runs `dsh-superagent` from the local checkout
`/home/wsh-aicube/workspace/dsh-superagent-prototype` (the `superagent` profile links to it), and the
agent account has no write access to its upstream `deepseek-ai/dsh-superagent-prototype`. This branch
therefore carries the worker-supervision change as a patch that the deployment owner applies to that
checkout.

### What it does

- A worker whose turn ends without `orchestrator_report` is reported `waiting`; the Executor now
  reminds it to continue. One minute after the turn ended it queues a text Input — "Continue the
  assigned work now. When it is complete, report ready; when nothing remains, report dropped. Do not
  end a turn without a report." — which wakes the worker in a worker slot.
- Every later turn that ends without a report arms another reminder, with the wait doubling up to
  30 minutes. The reminders continue while the Assignment runs and the service runs.
- A `ready` or `dropped` report (the task marked complete), a `blocked` or `failed` report, a person's
  message, a stop or the end of the Assignment ends the reminders. A worker that marked the task
  complete is never reminded.
- It lives in the Executor process, so it needs no extra Session or worker slot of its own and cannot
  exit while the service runs. `blocked`/`failed` workers still wait for a person by design, and
  passing provider/network failures keep their three automatic transient retries.

### Files

`patches/0001-feat-executor-supervise-idle-workers.patch` is the change against `8666c08`
(`docs(skill): record the debug-loop baseline test and close what it found`), the commit the running
checkout is based on. It touches:

- `src/core/tickets.ts`, `src/core/engine.ts`, `src/core/index.ts` — `supervise`, which queues the
  reminder as a text Input only for an open ticket with a running Assignment that waits on nobody.
- `src/executor/dsh.ts` — the per-Assignment reminder timer, armed when a worker's turn ends without a
  report and disarmed on handoff, failure, stop, dispose and the next turn.
- `tests/core-engine.spec.ts`, `tests/runtime-concurrency.spec.ts` — the new tests.
- `docs/003-execution.md` — the behaviour, under "Supervision".

### Apply

```sh
cd /home/wsh-aicube/workspace/dsh-superagent-prototype
git apply --check patches/0001-feat-executor-supervise-idle-workers.patch
git apply patches/0001-feat-executor-supervise-idle-workers.patch
pnpm typecheck && pnpm test && pnpm build
systemctl --user restart dsh-superagent.service
```

The checkout has unrelated uncommitted changes (the Feishu image work); the patch neither touches them
nor conflicts with them. `git apply --check` was run both on a pristine `8666c08` tree and on one
carrying those uncommitted changes, and passed on both.

### Verification

- `pnpm typecheck`: clean.
- `pnpm test`: 1213 of 1216 pass. The three failures — `tests/sources.spec.ts` "feishu event consumer >
  takes in the event lines it reads …", and `tests/runtime.spec.ts` "runs setup again while the Feishu
  bot check failed …" and "writes worker shims and the agent environment …" — also fail on the unpatched
  `8666c08` in this environment, so they are unrelated to this change.
- `pnpm build`: clean (`lib/` rebuilt).
- New tests: a worker whose turn ends without a report gets the reminder after 59 s + 1 s and wakes
  (`tests/runtime-concurrency.spec.ts`); a worker that reported `ready` gets no reminder; the Engine
  refuses a reminder for a ticket that ended or waits on a person (`tests/core-engine.spec.ts`).

### Remaining step

The patch is not applied to the running service: the product checkout is outside a ticket's write
scope, so the deployment owner applies it and restarts `dsh-superagent`. Without that step the running
workers behave exactly as before.
