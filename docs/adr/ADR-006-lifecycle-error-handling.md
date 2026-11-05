# ADR-006: Lifecycle Error Model

## Status

Accepted

## Context

Lifecycle operations may fail for many reasons.

Examples include:

* Component startup failures.
* Component shutdown failures.
* Context cancellation.
* Context deadline expiration.
* Resource exhaustion.
* Dependency failures.

A common approach is to propagate component errors through the lifecycle system.

Examples include:

```go
type LifecycleError struct {
    Component string
    Operation string
    Cause     error
}
```

or:

```go
errors.Join(...)
```

containing multiple component failures.

These approaches expose lifecycle implementation details to callers. They also encourage applications to couple business logic to lifecycle internals.

The project requires an error model that:

* Remains simple.
* Remains stable.
* Preserves separation of concerns.
* Avoids turning lifecycle orchestration into a diagnostics framework.

## Decision

The lifecycle manager shall expose lifecycle-level errors only.

The lifecycle manager shall not expose:

* Component identities.
* Component error values.
* Component failure details.
* Timeout details.
* Joined errors.
* Error aggregation structures.

The lifecycle manager reports lifecycle outcomes.

Detailed diagnostics belong in interceptors and observability systems.

## Public Error Surface

The public lifecycle error surface consists of a single error:

```go
var ErrStartFailed = errors.New("lifecycle start failed")
```

`Start` is the only lifecycle operation that returns an error. `Stop` returns
nothing. There is no `ErrStopFailed`, no `ErrQuiesceFailed`, and no timeout-specific
error.

No additional lifecycle errors are exposed. `ErrUnusable` (ADR-017) is not
a lifecycle outcome. A component wraps it into an error that it gives the
lifecycle, and the lifecycle never returns it.

## Startup Errors

If startup cannot be completed successfully:

```go
err := lifecycle.Start(ctx)
```

returns:

```go
ErrStartFailed
```

The caller is informed that lifecycle startup failed.

The caller is not informed which component failed.

The caller is not informed why the component failed.

Those details belong in observability systems.

## Shutdown Errors

Shutdown returns nothing:

```go
lifecycle.Stop(ctx)
```

There is no recovery from shutdown, so there is nothing to return. `Stop` runs the
quiesce pass and then teardown, in dependency order, to completion. It does not
report per-component success or failure to the caller.

Component-level shutdown problems are observed through interceptors and
observability, not through a return value.

## Quiesce Errors

Quiesce is the first pass of `Stop`. Applications do not invoke it directly.

`Quiescer.Quiesce` returns no error at all. Quiesce has no public error surface
and no framework-visible failure mode. There is no `ErrQuiesceFailed` and no
`ErrDrainFailed`.

## Timeout Errors

There are no timeout errors.

The shutdown deadline is observational. The framework does not abandon the
traversal when the deadline expires. It returns no timeout error. It keeps
waiting for the operation to complete. It reports the overrun once the
operation returns (ADR-005). A component that never returns is never
reported. Nothing observes the deadline while the wait is in progress.

A start that exceeds its deadline is handled as an ordinary start failure and
surfaces as `ErrStartFailed`. The lifecycle manager does not distinguish a start
timeout from any other start failure at the public API level.

## Component Panics

A component that panics in a lifecycle method is treated exactly as one that
returns the corresponding failure for that phase. A panic is not a distinct
public outcome.

A panic during `Start` is a start failure: the lifecycle manager recovers it and
surfaces `ErrStartFailed`, indistinguishable at the public API from any other
start failure.

The lifecycle manager recovers a panic during `Quiesce` or `Stop`. The pass
continues in dependency order to completion. Shutdown returns nothing, so a
recovered shutdown panic changes no return value. The pass is never abandoned.

This holds uniformly for graph components and boundary components. The panicking
component's identity and panic value are diagnostics, never a lifecycle return
value.

Interceptors cannot report that diagnostic, because a panic unwinds past them.
Recovery happens above the whole chain. An interceptor observes a panic only if
it defers a recover of its own. A sibling's interceptors never see it at all. A
recovered panic is therefore reported directly, as one record through
`log/slog`'s package-level default logger at Error level, carrying the panic
value and the stack. It shares the channel and the reasoning for it with the
other records that Yama emits (ADR-005).

## Startup Failure Cleanup

If startup fails once the levels are running:

```text
Start
  ↓
Failure
  ↓
Stop (quiesce pass, then teardown)
  ↓
ErrStartFailed
```

The lifecycle manager runs the same internal shutdown sequence that `Stop`
performs, scoped to the levels that the traversal reached and, within them, to
the components that came up. It runs whether or not any component came up.

Shutdown produces no error, so it does not alter the public error returned.

The caller receives:

```go
ErrStartFailed
```

because the lifecycle operation that failed was startup.

Detailed cleanup diagnostics belong in observability systems.

## Lifecycle Call States

Before it runs any level, `Start` observes the caller's context. A context already
canceled or past its deadline returns `ErrStartFailed` having started and torn
down nothing.

Any failure once the levels are running has already run startup-failure
cleanup over everything the traversal reached. This holds even when the
failing level was the first and no component came up, because the cleanup
pass ran either way. The lifecycle is then stopped, as it is after a
completed `Stop`, and a later `Start` runs the levels again. The lifecycle
is unusable only when the failing component's error wraps `ErrUnusable`
(ADR-017). The component says so when a second start must not run on the
state that the failure left behind.

A `Lifecycle` is therefore in one of three states. `Start` and `Stop` are
serialized against each other. A `Stop` issued while a `Start` is running
waits for that `Start` to finish rather than interleaving with it.

| State | `Start` | `Stop` |
| --- | --- | --- |
| Stopped — never started, or fully stopped | runs the levels | no-op |
| Started | no-op, returns nil | runs both shutdown passes |
| Unusable — a component's error wrapped `ErrUnusable` (ADR-017) | returns `ErrStartFailed` without re-running | no-op; cleanup already ran |

Both operations are idempotent in the same sense. A second call in a state
where the work is already done, or in the unusable state, does that work
no second time. It reports the same outcome as the first call. This is what
lets `Stop` be called unconditionally after a failed `Start`. The caller is
not required to know whether startup-failure cleanup already ran. *Startup
Failure Cleanup* above depends on this.

`Start` after a completed `Stop` runs the levels again. This is the restart
behavior that ADR-003's Non-Goals describes: permitted, unpromised, and the
caller's to judge.

## Shutdown Always Completes

Shutdown runs the quiesce pass and the teardown pass in dependency order, to
completion. Neither pass returns an error, and the traversal is never abandoned to
reclaim liveness.

Because the framework waits for each component rather than returning early, a
hung component stalls everything after it in the traversal until the orchestrator
sends SIGKILL. This is an accepted consequence of preserving reverse-topological
ordering. External liveness is bounded by SIGKILL, not by a returned error.

After shutdown completes, nothing is returned. Component-level shutdown outcomes
are available only through interceptors and observability.

## Diagnostics

Detailed diagnostics are intentionally separated from lifecycle outcomes.

Examples of diagnostic information include:

* Component identity.
* Duration.
* Timeout occurrence.
* Original component error.
* Dependency context.

This information is provided through interceptors and observability integrations.

The lifecycle manager itself does not expose this information.

## Rationale

### Separation of Concerns

Lifecycle orchestration and diagnostics are separate responsibilities.

The lifecycle manager determines:

```text
Did startup succeed?
```

Observability systems determine:

```text
Why did it fail?
Which component failed?
What error occurred?
```

### Stable API

Lifecycle-level errors remain stable even as component implementations evolve.

The lifecycle manager does not leak implementation details into public APIs.

### Simplicity

Most callers can only make one meaningful decision:

```go
if err != nil {
    ...
}
```

Detailed component-level error handling rarely influences lifecycle behavior.

Exposing those details increases complexity without providing proportional value.

### Observability-First Design

Component-level diagnostics are more useful when:

* Logged.
* Traced.
* Measured.
* Alerted upon.

rather than embedded in lifecycle return values.

## Consequences

### Positive

* Minimal public API.
* Stable error model.
* Clear separation between orchestration and diagnostics.
* No error aggregation complexity.
* No component identity leakage.

### Negative

* Callers cannot inspect component failures through lifecycle return values.
* Applications must use observability tooling to diagnose failures.

### Accepted Trade-Off

The project prioritizes operational simplicity and observability over detailed lifecycle return values.

## Rejected Alternatives

### Lifecycle Error Hierarchies

Example:

```go
type LifecycleError struct {
    Component string
    Operation string
    Cause     error
}
```

Rejected because it exposes lifecycle implementation details through the public API.

### Joined Errors

Example:

```go
errors.Join(...)
```

Rejected because callers rarely perform meaningful remediation based on individual lifecycle failures.

### Component Error Propagation

Example:

```go
return componentErr
```

Rejected because component errors are implementation details.

Lifecycle callers are interested in lifecycle outcomes.

### Timeout-Specific Errors

Example:

```go
ErrStartTimeout
ErrStopTimeout
```

Rejected because the framework does not return timeout errors at all. A start
timeout is an ordinary start failure surfaced as `ErrStartFailed`, and the
shutdown deadline is observational rather than an error. Timeout diagnostics
belong in observability systems.

## Non-Goals

The lifecycle error model does not provide:

* Component-level error inspection.
* Error aggregation APIs.
* Error hierarchies.
* Remediation frameworks.
* Retry frameworks.
* Failure classification systems.

The lifecycle manager reports lifecycle outcomes.

Observability systems report lifecycle details.
