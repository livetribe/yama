# Glossary

Shared terms for the PRD, ADRs, Architecture doc, and implementation plan. An
ADR or the Architecture doc uses a term from here rather than defining it
again in prose; a document that needs a new term proposes it here first,
in the same commit that introduces it.

- **Component** — a value created by a statement in the generated injector
  body. The single term for a graph value across every document; do not use
  "node" or "participant."
- **Graph component** — a component reached by walking the injector's
  dependency edges, as opposed to a boundary component.
- **Boundary component** — a component supplied at the call site via
  `WithBeginComponents`/`WithEndComponents` rather than appearing in the
  generated injector body. See ADR-009.
- **Lifecycle-capable component** — a component whose type implements at
  least one of `Starter`, `Quiescer`, `Stopper`.
- **Level** — one entry in the dependency-ordered list Yama computes over
  every component that occupies a level. Components in the same level have
  no ordering dependency between them.
- **Occupies a level** — a component is lifecycle-capable, or is
  dependency-only with a cleanup. A component with neither trait is
  traversed for ordering purposes but occupies no level of its own.
- **Lifecycle stub** — a hand-authored declaration of a lifecycle
  constructor, behind `//go:build yamainject`, stating the constructor's
  name, its signature, and the graph's providers. See ADR-011.
- **Derived injector** — the transient Google Wire injector Yama writes from
  a lifecycle stub. Yama removes it after a run; it is never committed. See
  ADR-011.
- **Lifecycle placeholder** — the declaration Yama writes into the derived
  injector file for each lifecycle stub. It carries the constructor's own name
  and whole signature, with a `panic` body. Google Wire does not read it as an
  injector template. See ADR-011.
- **Derived identifier** — a name Yama invents rather than copies from the
  application or from Google Wire's output. See ADR-013.
- **Cleanup** — a Google Wire cleanup function returned by a provider. Yama
  supports one for backward compatibility; it is not a lifecycle capability in
  its own right. See ADR-008.
- **Closer directive** — the comment `//yama:closer` on what builds a
  component: in the doc comment of a provider function's declaration, or on
  a `wire.Struct` entry in a provider set. See ADR-016.
- **Noclose directive** — the comment `//yama:noclose`, in the same
  positions as the closer directive. It states that the lifecycle does
  not close the component, and it stops the warning for an unmarked closer.
  See ADR-016.
- **Closer component** — a component that a provider with a closer
  directive builds, or that a graph builds from a struct type that a closer
  directive marks. Yama wraps it in a `Stopper` that calls its `Close`. The wrapped
  component is lifecycle-capable. See ADR-016.
- **WindDowner** — the value with a `WindDown` method that Yama injects
  into a graph, and the interface that names it. `WindDown` tells the
  lifecycle to stop and returns at once. See ADR-017.
- **Listener** — a `WindDowner` registered on a lifecycle with
  `AddListener`. The lifecycle calls it at the end of each shutdown, with
  the kept error or nil. See ADR-017.
- **Wind-down with an error** — a `WindDown` call with a non-nil error. A
  **bare wind-down** is a `WindDown` call with a nil error. See ADR-017.
- **ErrUnusable** — the error value that a component wraps into an error
  that it returns from `Start` or passes to `WindDown`, to say that the
  graph must not start again. See ADR-017.
- **Unusable** — the lifecycle state after a shutdown in which an error
  wrapped `ErrUnusable`. `Start` returns `ErrStartFailed`, and `Stop` does
  nothing. See ADR-006 and ADR-017.
- **Reached level** — a level that the startup traversal entered before it
  stopped. On a startup failure, the level that failed is reached, and the
  levels after it are unreached. See ADR-015.
- **Target package** — a package that a run generates for, named by the
  command's package-pattern argument. See ADR-012.
- **Work item** — one target package's participation in one run. It records
  what that package moved aside, and its type states the package's outcome.
  See ADR-014.
- **Plan** (rejected term) — a description of execution, separate from the
  code that performs it, that an engine would read. Yama's ordered level
  list is not a plan: see ADR-004.
