\description{"Run a Starlark smart test script and report the checks it declared as one aggregate verdict."}
\requires{"actionbox"}
\extra_inputs_schema{default={}}

Run the Starlark smart test in \input{script, required} and report every check
it declared as \output{result, schemaRef="schemas/result.json"}, an aggregate
verdict.

The script is the same dialect the Signadot smart test job runner executes: the
`smart_test` module declares checks and records errors, and the `http` module
makes requests with the step's routing context already applied.

```python
resp = http.get("http://location.my-ns:8081/locations")

status = smart_test.check("locations returns 200")
if resp.status_code != 200:
    status.errorAttrs(endpoint="/locations").error("got {}", resp.status_code)

body = smart_test.check("locations is non-empty")
if len(resp.json()) == 0:
    body.error("no locations returned")
```

**Inputs as globals.** Every input on the step becomes a predeclared Starlark
global named by its input name: JSON inputs decode to native Starlark values
(dicts, lists, ints, strings), plain inputs to strings. Input names must be
valid Starlark identifiers, and an input whose name collides with a built-in
module (`http`, `json`, `time`, `smart_test`, …) is rejected rather than
allowed to shadow it.

**Extra_input schemas.** Extra_inputs on this action default to `{}` (the
permissive "accept any" JSON Schema) when the plan author doesn't declare one —
the compile pass fills them in. That keeps the input routed to
`./context/<name>.json` so the script sees a properly-typed value.

**Routing key injection.** When the step has `routingContext` set (which
exposes `SIGNADOT_ROUTING_KEY`), `http` requests made by the script carry
routing-key headers across all supported propagation formats — OTel baggage,
tracestate, Jaeger, Datadog, and any `customHeaders` from the cluster's config.

**Traffic capture is not available in a plan step.** The `capture=True` request
option belongs to a smart test *job*, which runs inside a capture session the
control plane opens for it. A plan step has no such session, so `capture=True`
is inert here and the step logs a warning that no capture ID was found. Use a
smart test job when you need the captured traffic.

\input{results_file} is a path to append the raw check stream in NDJSON format.
Multiple invocations can append to the same file.

**Exit codes:**

- `0` — the script ran to completion (checks may have failed — inspect the
  aggregate)
- `1` — error (bad flags, unreadable inputs, script error, or a script that
  declared no checks)

**Output format:**

The `result` output is an aggregate: `failed` counts checks that recorded at
least one error, not errors, so a check that fails three times counts once.

```json
{
  "total": 2,
  "failed": 1,
  "checks": [
    {"name": "locations is non-empty"},
    {
      "name": "locations returns 200",
      "errors": [
        {
          "scriptRef": {"file": "direct.star", "line": 5, "col": 51, "callNum": 0},
          "message": "got 503",
          "attrs": {"endpoint": "/locations"}
        }
      ]
    }
  ]
}
```

## Authoring rules

Use `smart-test` when the assertions need control flow — iterating a collection,
chaining requests where each depends on the last, retrying, or building a
request from a previous response. A script keeps that logic in one step instead
of spreading it across a chain of `request-http` and `check` steps.

**When NOT to use `smart-test`:**

- **For a single request and a single assertion.** A `request-http` step
  followed by a `check` step says the same thing declaratively, and the
  capture output is available to later steps. Reach for a script when the
  step count starts growing, not for the first one.
- **When you need the captured traffic.** Traffic capture is a job-only
  feature (see above); a plan step cannot produce it.

`smart-test` emits the same aggregate shape `check-aggregate` produces and
consumes, so a suite can mix smart tests and individual `check` steps and gate
them all on one `failed` count.

```sh
set -- \
  --script ./context/script \
  --context-dir ./context

[ -f ./context/results_file ] && set -- "$@" --results-file "$(cat ./context/results_file)"

actionbox smart-test "$@" > ./outputs/result.json
```
