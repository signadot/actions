\description{"Compare two traffic capture sessions and report what differs."}
\requires{"actionbox"}

Compare \input{baseline, required} against \input{target, required} — two closed
capture sessions — and report the differences as
\output{diff, schemaRef="schemas/diff.json"} and as
\output{result, schemaRef="schemas/result.json"}, a verdict.

\input{name, default="traffic diff"} names the comparison in the verdict, so a
plan running several can tell them apart.

The verdict carries one check per capture point — a workload and a direction —
which is the granularity at which a difference is worth reporting: "the location
service's responses changed", rather than one check for the whole run. Each
recorded difference becomes an error on that check, with the operation, the path,
and the noise classification the learned models assigned it.

**Gating.** Wire `result` into a `check-aggregate` step and the diff sits
alongside `smart-test` and `check` verdicts under one `failed` count, with no
expression to write:

```yaml
- id: gate
  action: check_aggregate
  args:
    refs:
      traffic: steps.diff.outputs.result
      tests: steps.run_target.outputs.result
```

For a narrower gate, declare `diff` as an extra_input on a `check` step and write
an Expr expression over it — `noise` on each diff op is what distinguishes an
expected difference from a meaningful one.

**Exit codes:**

- `0` — a diff was computed, **including one full of differences**. Inspect the
  verdict. Failing the step on a red diff would fail it before `check-aggregate`
  could report what the diff found, which is what the plan ran it for.
- `1` — error (a session was not readable, or the diff timed out)

## Authoring rules

**Both sessions must belong to this plan execution.** Captures are grouped by the
workload that produced them, and a plan execution's captures carry the execution's
own ID as that name, so sessions from two different executions never pair up and
every difference reads as unpaired.

**The two recorded groups must issue the same requests.** Pairing within a capture
point matches requests by where in the script they were made, so a baseline and a
target that send different requests, or the same ones in a different order, do not
line up. Point both at the same script and vary only the routing context.

**The diff carries payloads.** Both sides' captured requests and responses are
embedded in `diff`, bodies included, so it grows with the traffic recorded and the
server computes it inline under a one-minute limit. A comparison over a few
hundred requests per side will fail as a timeout. Keep the recorded step count
modest until summarization exists.

```sh
set -- \
  --baseline "$(cat ./context/baseline)" \
  --target "$(cat ./context/target)" \
  --context-dir ./context

[ -f ./context/name ] && set -- "$@" --name "$(cat ./context/name)"

actionbox diff-capture "$@"
```
