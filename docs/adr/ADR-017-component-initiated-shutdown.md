# ADR-017: A Component Calls `WindDown`

## Status

Proposed

## Context

`RunUntilSignal` starts the lifecycle, waits, and calls `Stop` (ADR-007). Two
events end the wait: an OS signal, or a done context. Both come from outside
the graph. A component has no way to end the wait.

A component can learn that the application must stop. A server's `Serve`
returns an error. A worker loses a lease that it cannot get back. Today the
application wires that path by hand. It makes a cancellable context, gives
the cancel function to each such component through a provider parameter,
and passes the context to `RunUntilSignal`. The component calls the cancel
function. This works, and it has two costs.

The first cost is the context that `Stop` receives. A signal ends the wait,
and `RunUntilSignal` gives `Stop` the caller's context, which is not done. A
cancel ends the wait, and the same call gives `Stop` a context that is done.
A component that drains in `Quiesce` under the pass context then gets no
drain time. Each such component wraps the context with
`context.WithoutCancel` before it drains. Each component repeats that wrap.

The second cost is the exit status. `RunUntilSignal` returns nil when the
context is done. The application returns nil, and the process exits with
status zero after it logged a failure. A supervisor sees a clean exit.

A second problem is separate from the hand-wired path. ADR-006 made the
lifecycle unusable after any level failure during `Start`, so a port that
was in use made the lifecycle permanently unusable. A completed `Stop`
leaves the same torn-down graph, and ADR-006 allowed `Start` after it.

## Decision

### The `WindDowner` interface

Package `yama` exports one interface:

```go
type WindDowner interface {
	WindDown(err error)
}
```

`WindDown` tells the lifecycle to stop, and returns at once. It never
blocks, and it never runs a lifecycle pass on the caller's goroutine. The
lifecycle runs `Stop` itself, with a context that is not done and has no
deadline. A call with a non-nil `err` is a **wind-down
with an error**. A call with a nil `err` is a **bare wind-down**. The table
in *States and events* gives the effect of a call in each state.

### `ErrUnusable`

Package `yama` exports one error value:

```go
var ErrUnusable = errors.New("lifecycle unusable")
```

A component wraps `ErrUnusable` into the error that it returns from `Start`,
or into the error that it passes to `WindDown`, when the graph must not
start again. The lifecycle tests each error that it receives with
`errors.Is`. Any other error says that this run failed, and nothing more.

### The lifecycle keeps one error

The lifecycle keeps the first error that it receives during a run. `Start`
clears the kept error. A wind-down with an error sets it when none is kept.
A level failure sets it to `ErrStartFailed` when none is kept, because
ADR-006 reports no component error through the public API. The lifecycle
also notes when an error that it received wraps `ErrUnusable`. That note
does not depend on which error the lifecycle kept.

### Yama injects the `WindDowner`

A provider that needs the `WindDowner` declares a parameter of type
`yama.WindDowner`:

```go
func NewServer(cfg Config, wd yama.WindDowner) *Server
```

Yama supplies the value. The derived injector that Yama writes from each
lifecycle stub (ADR-011) changes in two ways:

* its `wire.Build` call gains one provider from the runtime-support package
  (ADR-010), which returns a `yama.WindDowner`, and a `wire.Struct` entry
  for a result struct;
* its first result is that struct. The derived injector file declares the
  struct with two fields: one of the stub's first result type, and one of
  type `yama.WindDowner`. The cleanup and error results stay as they are.

Google Wire's output shows the construction of the `WindDowner` as one more
statement in the injector body. The struct literal is the last statement.
The emitter takes the field values from that literal. It emits the stub's
own results as ADR-011 specifies. When a provider consumes the
`WindDowner`, the emitted constructor passes the value to the lifecycle
builder through a method that takes a `yama.WindDowner`. The value forwards
each `WindDown` call to the lifecycle that the builder builds. When no
provider consumes the value, the emitted constructor omits the statement
and the builder call. The generated file does not change for such a graph.

A `WindDowner` implements none of `Starter`, `Quiescer`, and `Stopper`. It is
a component that occupies no level, like any other dependency-only
component with no cleanup.

### Listeners

Package `yama` exports a second lifecycle interface and an adapter:

```go
type LifecycleHandle interface {
	Lifecycle

	AddListener(WindDowner)
}

type WindDownerFn func(error)
```

The lifecycle builder's `Build` returns a `LifecycleHandle`. A stub that
declares `yama.Lifecycle` as its lifecycle result still compiles, because
a `LifecycleHandle` is a `Lifecycle`. A stub that declares
`yama.LifecycleHandle` in that position gets `AddListener`.

A listener is a `WindDowner`. The lifecycle calls each listener's
`WindDown` once at the end of each shutdown, after both passes complete.
The listeners are the last calls of a shutdown. The argument is the kept
error, or nil when the lifecycle kept none. An application can add a
listener between a shutdown and the next `Start`. The lifecycle calls that
listener immediately. The argument is the error that the shutdown kept, or
nil. A listener that an application adds during a shutdown is called at
the end of that shutdown. A listener that an application adds before the
first `Start`, or after a `Start`, waits for the next shutdown.
`WindDownerFn` adapts a function to `WindDowner`, so an application
registers a listener with one literal.

The `Lifecycle` interface does not change.

### States and events

The lifecycle has five states. ADR-006 describes three of them:
`Stopped`, `Started`, and `Unusable`. This ADR names two more, because a
`WindDown` call can arrive while a call is in progress. The lifecycle is in
`Starting` while `Start` walks the levels, and in `Stopping` while the
passes run. A level failure inside `Start` runs the passes too (ADR-006,
*Startup Failure Cleanup*), so the lifecycle is in `Stopping` during that
cleanup. ADR-006's table for `Start` and `Stop` keeps its three rows, and
this ADR rewrites the cause in its `Unusable` row. This table adds the two
`WindDown` events and the level failure.

```mermaid
stateDiagram-v2
    [*] --> Stopped

    Stopped --> Starting : Start
    Stopped --> Stopping : wind-down with an error

    Starting --> Started : every level started
    Starting --> Stopping : a level failed, cleanup inside Start

    Started --> Stopping : Stop
    Started --> Stopping : WindDown, the lifecycle runs Stop

    Stopping --> Stopped : passes done, listeners called
    Stopping --> Unusable : passes done, ErrUnusable seen, listeners called
```

| State | Bare wind-down | Wind-down with an error | A level fails |
| --- | --- | --- | --- |
| Stopped | no-op | shutdown runs over no levels, keeps the error | not possible |
| Starting | shutdown begins once `Start` returns | the same, and keeps the error | cleanup runs inside `Start`, keeps `ErrStartFailed` |
| Started | shutdown begins | shutdown begins, keeps the error | not possible |
| Stopping | no-op | keeps the error when none is kept | not possible |
| Unusable | no-op | no-op | not possible |

In `Starting`, `WindDown` takes effect once `Start` returns, because the
lifecycle serializes `Start` and `Stop` (ADR-006). A component can call
`WindDown` from its own `Start`. `Start` still starts every level and
returns nil. The lifecycle then runs `Stop`.

Every shutdown ends in `Stopped`, or in `Unusable` when an error that the
lifecycle received wraps `ErrUnusable`. The cleanup after a level failure
is one such shutdown. `Start` returns `ErrStartFailed` after it, as ADR-006
defines. The lifecycle is then in `Stopped`, and a later `Start` runs the
levels again. ADR-006 said that every level failure makes the lifecycle
unusable. ADR-006 now states this rule instead.

In `Unusable`, `Start` returns `ErrStartFailed`, and `Stop` is a no-op.
ADR-006 describes this state.

### `RunUntilSignal`

`RunUntilSignal` keeps its signature and takes a `Lifecycle`. When the
value is also a `LifecycleHandle`, `RunUntilSignal` does these steps in
order:

1. It starts the lifecycle. When `Start` fails, it returns the error from
   `Start`.
2. It registers a listener. It registers after `Start` so that the result
   of an earlier run does not end the wait at once.
3. It waits for an OS signal, a done context, or the listener.
4. On a signal or a done context, it calls `Stop` with the caller's
   context, as ADR-007 specifies.
5. It returns the error that the listener received, or nil.

When the value is not a `LifecycleHandle`, `RunUntilSignal` behaves as
ADR-007 specifies.

## Rationale

### The error is the argument

The usual caller is a serve goroutine or a lease watcher. It holds an error
and no context. An error argument is what that caller has. It also leaves
nothing to misread. `WindDown(nil)` is a bare wind-down. `WindDown(err)` is
a wind-down with that error.

ADR-006 hides the error that a component returns from `Start`, because the
lifecycle reports the outcome of its own operation there. The error that a
component passes to `WindDown` is the component's own report, handed to
the lifecycle for delivery. The lifecycle delivers it unchanged. A level
failure stays hidden. The kept error is then `ErrStartFailed`.

### The lifecycle runs `Stop`

A `main` that does not use `RunUntilSignal` waits on its own events. It has
no way to learn that `WindDown` was called at the moment of the call. If
the lifecycle only recorded the call, that `main` would never stop. The
lifecycle therefore runs `Stop` itself, and tells the application through
the listeners when shutdown is complete.

### The lifecycle owns the record

`Stop` already runs its passes once. A `WindDown` call is one more fact
about the same shutdown, and it needs the same guard. A record outside the
lifecycle cannot know that `Stop` began. A `Stop` outside the record cannot
know that `WindDown` was called. One owner answers, for both calls, whether
shutdown began.

### The component says whether the graph is unusable

ADR-006 made the lifecycle unusable after every level failure, because the
cleanup pass ran and a second `Start` would start on top of a torn-down
graph. The Context states that a completed `Stop` leaves the same graph.
The rule gave two names to one end state.

The component knows whether its failure poisons the graph. A port in use
does not. A store that found its files corrupt does. `ErrUnusable` lets
the component say so in the error that it returns from `Start`, and in the
error that it passes to `WindDown`. One `errors.Is` test serves both
errors, so the two cases cannot disagree. A sentinel lets the component
wrap its own error with `%w` and lose nothing. A struct type would add a
field that the wrapped error already carries.

The lifecycle notes `ErrUnusable` apart from the kept error. The kept error
is the first one, because that error began the shutdown and the listeners
report it. A later error that wraps `ErrUnusable` must still count, or a
harmless first error would hide a fatal one.

### A new interface, not `Stopper`

A `Stopper` is a lifecycle-capable component. A value of that type in the
graph occupies a level, and the teardown pass calls its `Stop`. A value of
that type would therefore stop the lifecycle during the pass. Yama would
need a rule to keep its own value out of the levels.

The two calls also have opposite contracts. A component's `Stop` blocks
until the component is down, and Yama calls it. `WindDown` returns at once,
and a component calls it. One method name for both hides that difference
from a reader.

`WindDowner` declares no capability method, so the injected value is a
dependency-only component by the existing rules. Yama needs no exclusion
rule.

### A second interface, not a method on `Lifecycle`

ADR-007 freezes `Lifecycle` and says that nothing is left to add to it.
This ADR adds nothing to it. `LifecycleHandle` embeds `Lifecycle` and adds
`AddListener`, so the frozen type keeps its two methods, and a `main` that
holds a `Lifecycle` compiles as it is. ADR-007 also rejects registration
APIs. Those build the graph, and Google Wire keeps that job. `AddListener`
registers nothing in the graph. It names a callback for the end of a
shutdown.

### `WindDown` returns at once

A request handler or a serve goroutine is the usual caller. If `WindDown`
ran the passes on that goroutine, the server's drain in `Quiesce` would
wait on the handler. The handler would wait on the drain. The passes run on
a goroutine that the lifecycle owns.

### A listener is a `WindDowner`

The listener is the one place where `RunUntilSignal`, or a `main` that
does not use it, learns the kept error. A `Stopper` as the listener would
carry a context and no error, and this ADR rejects an error on a context.
`WindDowner` already has the right method. A component calls it on the
injected value to begin a shutdown, and the lifecycle calls it on each
listener to report the end of one.
`WindDownerFn` exists so that a `main` registers a listener without a named
type.

### The listeners report every shutdown

A listener is called at the end of each shutdown, not once per lifecycle.
An application that restarts (ADR-003) then hears the end of each run
through the same listener. A wind-down with an error in `Stopped` runs a
shutdown over no levels, so the listeners hear that error too. A listener
that an application adds after a shutdown gets the result of that
shutdown immediately, so no application has to ask whether it was late.

### A result struct on the derived injector needs no detection

Google Wire rejects a provider that no injector result needs. A provider for
the `WindDowner` in every derived injector would therefore fail every graph
with no parameter of that type. Yama has no low-cost way to learn which
graphs take the parameter, because a provider set can come from any package.

Google Wire allows one output value per injector, and the stub's first
result already takes it. A result struct that holds the stub's first result
and a `yama.WindDowner` puts both inside that one output value. Google Wire
then builds the `WindDowner` for every graph and reports no unused
provider. Its output also shows whether any provider consumed the value, so
the emitter needs no scan of the provider sets.

### Only an error must be kept

An error is a failure report. A bare wind-down asks for a state that the
lifecycle reaches on its own, or for a state that it is in already.

In `Stopping`, a wind-down with an error keeps the error, so a component
that fails during a signal-driven drain still reports its error through
`RunUntilSignal`. A bare wind-down in `Stopping` asks for what is in
progress.

In `Stopped`, a wind-down with an error is a fault. Nothing runs, so the
caller is a provider inside the constructor, or a goroutine that outlived
the previous run. The lifecycle runs a shutdown over no levels and gives
the listeners the error, so the fault reaches the application instead of a
silent drop. A bare wind-down in `Stopped` asks for the current state.

## Consequences

### Positive

A component stops the application with one call on a value that it already
has. The application writes no cancel function. After `WindDown`, the
passes run under a context that is not done, so a drain in `Quiesce` gets
its time with no `context.WithoutCancel` wrap.

The `Lifecycle` interface does not change, and neither does the signature
of `RunUntilSignal`, so an existing `main` compiles as it is. A
`LifecycleHandle` assigns to a `Lifecycle`, so a stub that declares
`yama.Lifecycle` compiles as it is.

An application learns that shutdown is complete through a listener,
whatever began the shutdown.

A failure inside a component reaches the process exit status.
`RunUntilSignal` returns the error.

A level failure no longer makes the lifecycle permanently unusable. The
component decides, with `ErrUnusable`, and the lifecycle applies one rule
to a `Start` error and to a `WindDown` error.

The record and the shutdown passes share one owner, so the no-op cases are
one table.

### Negative

The public API gains two interfaces, one adapter type, and one error
value, and `Build` returns `LifecycleHandle`. Three records of that
surface change: the API surface golden, the PRD's list of the public API,
and the Public API Reference in the Architecture document, which ADR-007
names as the catalog to update. Each gains `WindDowner`, `WindDownerFn`,
`LifecycleHandle`, and `ErrUnusable`.

ADR-006's state table and its rule for a failed `Start` change. A level
failure ends in `Stopped` unless the component's error wraps
`ErrUnusable`. An application that relied on `ErrStartFailed` from every
later `Start` after a failure no longer gets it.

The derived injector is no longer the stub's `wire.Build` call unchanged,
and its first result is a struct instead of the stub's first result.
ADR-011 states both rules, and both change.

The runtime-support package exports one provider and one builder method for
the `WindDowner`.

The emitter reads two more statements from Google Wire's output: the
`WindDowner` construction and the result struct literal. It routes the
`WindDowner` to the builder instead of a level. It omits the `WindDowner`
when no provider consumed it. It emits the stub's results from the struct's
fields.

The guide gains a section on `WindDown`, `ErrUnusable`, the listeners, and
the state table.

### Accepted Trade-Off

A `WindDowner` reaches graph components only. A boundary component
(ADR-009) is a runtime object that the application supplies through an
`Option`, so Yama injects nothing into it. An application that wants a
boundary component to stop the lifecycle gives that component a way to
reach the `Lifecycle` after the constructor returns.

After `WindDown`, the passes run under a context that the lifecycle
supplies, not the application's. The application can put values on the
context that it gives `Stop`. Those values do not reach the components in
that case.

An application that already provides a `yama.WindDowner` of its own fails at
generation with Google Wire's duplicate-provider error. Yama owns that type.

A goroutine from a previous run can call `WindDown` with an error after the
lifecycle stopped. The listeners then hear a stale error, and an application
that restarts (ADR-003) hears it between two runs. When that error wraps
`ErrUnusable`, the next `Start` fails. ADR-003 promises nothing for restart.

A component that wraps `ErrUnusable` by mistake makes the lifecycle
permanently unusable. The component must use `ErrUnusable` with care.

## Rejected Alternatives

### The application injects a cancel function

The application makes a cancellable context. It gives the cancel function
to components through a provider parameter, and it passes the context to
`RunUntilSignal`. Applications do this today, and the Context describes it.
Rejected for the two costs of the hand-wired path that the Context states.
Each component that drains wraps the context, and the exit status is lost.

### The error travels on the context

`WindDown` takes a context, and two functions put an error on a context
and read it back. `Stop` then gives the error to every pass and every
interceptor through the context that they already receive, as ADR-007
gives them the component. Rejected for three reasons. The usual caller
holds no context and would make one to carry one value. A
`context.Context` parameter signals cancellation and a deadline, and
neither means anything to `WindDown`. A caller that passes a live context
by habit would record a bare wind-down and lose the error.

### Inject the existing `Stopper` interface

A provider takes a `yama.Stopper`, and its `Stop` asks the lifecycle to
stop. Rejected. The Rationale states why. The value would occupy a level, and
the teardown pass would call its `Stop`. One method name would carry two
opposite contracts.

### `WindDown` runs the passes on the caller's goroutine

`WindDown` calls `Stop` on the caller's goroutine and returns when shutdown
is complete. Rejected, because the usual caller is inside a component that
the passes must drain. The Rationale states the deadlock.

### `WindDown` records the call, and the application runs `Stop`

`WindDown` records the call and wakes `RunUntilSignal`, which calls `Stop`
with the caller's context. Rejected, because a `main` that is not in
`RunUntilSignal` never learns of the call, so the application never stops.

### Every error makes the lifecycle unusable

ADR-006's rule stays, and a wind-down with an error ends in `Unusable` too.
Rejected, because the rule gives two names to one end state, as the
Context and the Rationale state. A port in use would make the lifecycle
permanently unusable, and a supervisor that restarts in process would have
no way to try again.

### No error makes the lifecycle unusable

The `Unusable` state goes away, and every shutdown ends in `Stopped`.
Rejected, because a component that found its state corrupt has no way to
say so, and the next `Start` runs on that state. `ErrUnusable` costs one
error value and one `errors.Is` test.

### A wind-down before `Start` takes effect once `Start` returns

The lifecycle keeps a record made in `Stopped`, and the first `Start`
consumes it. A provider inside the constructor can then call `WindDown`
with an error before anything starts. Rejected, because a goroutine from a
previous run can make the same record. The next `Start` then runs every
level and stops at once with a stale error. A provider that cannot proceed
returns an error from the constructor instead. Google Wire reports that
error, and nothing starts.

### `WindDown` reports whether it was too late

`WindDown` returns a `bool` that is false when the lifecycle ignored the call.
Rejected, because no caller needs it. A wind-down with an error during
`Stopping` gets the error kept. The lifecycle ignores a bare wind-down in
two cases only. The call asked for the state that the lifecycle is in. Or
the call asked for the state that the lifecycle reaches on its own.

## Non-Goals

This ADR does not add an exit code. The application maps the error that
`RunUntilSignal` returns to a status.

This ADR does not call `WindDown` on a panic or an error inside a
component. A component calls `WindDown` itself.

This ADR does not make `Stop` return early. `Stop` blocks until both passes
complete. The Decision changes `Stop` in three ways. The lifecycle can call
`Stop`. `Stop` calls the listeners after the passes complete. The state
after `Stop` can be `Unusable`.

This ADR does not add restart semantics. ADR-003 leaves restart unpromised.
A stale wind-down with an error between two runs is one more case that the
caller considers.

This ADR does not give components or interceptors the kept error. The
listeners receive it.

This ADR does not add a deadline for a shutdown that `WindDown` began.
