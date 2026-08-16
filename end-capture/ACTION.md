\description{"Close a traffic capture session so its captures can be compared."}
\requires{"actionbox"}

Close the capture session named by \input{session, required}, and report it as
\output{closed}.

A diff reads a session only once it is closed, so this is how a plan says
recording has stopped. It is not cleanup: the session belongs to the execution
and is closed when the execution finishes anyway, and expires on its own if that
is never observed.

Wire it after the steps whose traffic it is recording, so the close happens once
they are done:

```yaml
- id: end_baseline
  action: end_capture
  args:
    refs:
      session: steps.baseline.outputs.session
      after: steps.run_baseline.outputs.result
```

The `after` ref buys nothing but the dependency edge, which is what puts this
step after the recording step rather than beside it.

\input{wait, default="2s"} is how long to let in-flight captures land before
closing. This is not cosmetic. A capture is uploaded from a goroutine started
after the request has already been answered, and an upload that arrives at a
closed session is rejected — so closing the instant the last request returns
drops the tail of the session silently: the requests succeeded, the captures are
just missing.

**Exit codes:**

- `0` — the session is closed, including when something else closed it first
- `1` — error (no session named, or the API refused)

## Authoring rules

Pass `closed` rather than `session` to a downstream `diff-capture`. Both hold
the same ID, but referencing `closed` makes the diff depend on the close having
happened, which is what it actually needs.

```sh
set -- --session "$(cat ./context/session)" --context-dir ./context

[ -f ./context/wait ] && set -- "$@" --wait "$(cat ./context/wait)"

actionbox end-capture "$@"
```
