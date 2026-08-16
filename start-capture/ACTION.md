\description{"Open a traffic capture session that later steps record into."}
\requires{"actionbox"}

Open a traffic capture session owned by this plan execution and report its ID as
\output{session}, so later steps can record into it and a `diff-capture` step
can compare what they recorded.

A step records into the session by naming it:

```yaml
- id: baseline
  action: start_capture
- id: run_baseline
  action: smart_test
  captureSession: {ref: steps.baseline.outputs.session}
  routingContext: {ref: {sandboxRef: params.baseline_sandbox}}
```

\input{name} names the session; it defaults to this execution and step. \input{ttl}
bounds how long the session stays open if nothing closes it, as a Go duration
string such as `30m`. The server clamps it to between a minute and a day.

**Lifetime.** Nothing leaks if the plan never reaches its `end-capture` step. The
session belongs to the execution, so it is closed when the execution finishes
however it finishes, and the TTL closes it even if that is never observed. Ending
a capture explicitly is about deciding *when recording stops* — a diff reads a
closed session — not about cleaning up.

**Routing.** The session records the sandbox, route group and routing key from
the step's own `routingContext`, which the runner exposes as environment. This
describes what the session was opened to observe; where a recording step's
requests actually go is decided by that step's own `routingContext`.

\output{session_info, schemaRef="schemas/session_info.json"} carries the same
session as a structured value, for a step that wants more than the ID.

**Exit codes:**

- `0` — the session is open, and its ID is in the `session` output
- `1` — error. Unlike `check` or `smart-test` there is no "ran but
  unsuccessful" outcome: without a session, nothing downstream can record.

## Authoring rules

Use one `start-capture` per group of steps you want to compare. Two groups
recorded into two sessions is what makes a `diff-capture` meaningful.

**Both sessions must belong to the same plan execution.** Captures are grouped
by the workload that produced them, and a plan execution's captures carry the
execution's own ID as that name, so sessions from two different executions never
pair up and every difference reads as unpaired. Comparing two runs means two
groups of steps within one plan, not two runs of one plan.

**The compared steps must run the same script or request.** Pairing within a
capture point matches requests by where in the script they were made, so a
baseline and a target that issue different requests, or the same requests in a
different order, do not line up.

```sh
set -- --context-dir ./context

[ -f ./context/name ] && set -- "$@" --name "$(cat ./context/name)"
[ -f ./context/ttl ] && set -- "$@" --ttl "$(cat ./context/ttl)"

actionbox start-capture "$@"
```
