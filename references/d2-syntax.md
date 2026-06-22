# D2 syntax cheat sheet

The reference for writing `.d2` that compiles on the first try. Read this **before** writing
any `.d2` file. Every example below is verified against the `d2` CLI (v0.7+); copy the
patterns rather than improvising. Scope is what this skill actually emits — structural,
flow, sequence, ER, state, and multi-scenario diagrams — not the whole language.

The compiler is the final authority: a file ships only after `d2 file.d2 file.svg` exits 0
(Phase 2). This sheet exists to make that pass on the first attempt.

## Minimal skeleton

```d2
# comments start with '#'. There is no block-comment syntax — use one '#' per line.

a: Service A          # 'id: label' — the id is grep-able, the label is shown
b: Service B
a -> b: calls         # connection with a label
```

A node is `id: label`. Everything after the first `:` is the label, so labels may freely
contain spaces, colons, parens, and `&` without quotes: `a: handles (most) cases: yes & no`.
A bare `id` with no `: label` is fine too; the id is then shown verbatim.

## Connections

Four operators — pick by meaning:

```d2
a -> b      # directional
a <- b      # reverse
a -- b      # undirected (no arrowhead)
a <-> b     # bidirectional
a -> b -> c: pipeline   # chained; the label applies to EVERY segment, not just the last
```

Connecting an id that was never declared **silently creates it** — no error. A typo in a
node name therefore produces a stray node instead of a failure. Declare your nodes.

## Containers & nesting (the #1 compile-correctness rule)

Group with `{ }`. Reach into a container from outside with **dot notation** — `parent.child`:

```d2
api: API Layer {
  router: Router
  handler: Handler
  router -> handler        # edge inside the container: bare ids are fine here
}
db: Database
api.handler -> db: query   # edge crossing the boundary: MUST use dot notation
```

Why this matters: writing `handler -> db` at the top level does **not** error — it creates a
brand-new top-level `handler` node distinct from `api.handler`, silently producing a wrong
diagram. When an edge references something inside a container, always qualify it with the
full dotted path. One level of nesting is usually enough; deeper nesting is rarely worth it.

## Styling

Styles are set with `style.<key>: value` (dotted keys, not a nested `style: {}` block with
arbitrary names). Colors are hex strings or CSS color names.

```d2
n: Node {
  shape: hexagon
  style.fill: "#e3f2fd"
  style.stroke: "#1565c0"
  style.font-color: "#0d47a1"
  style.stroke-width: 2
  style.stroke-dash: 3        # dashed border
}
a -> b: edge {
  style.stroke: red
  style.stroke-width: 3
}
```

Valid style keys include: `fill`, `stroke`, `stroke-width`, `stroke-dash`, `font-color`,
`opacity`, `border-radius`, `font-size`, `bold`, `italic`, `filled`, `shadow`, `3d`,
`double-border`. An **unknown key is a hard compile error** (`invalid style keyword`), so do
not invent keys — e.g. it is `style.fill`, never `backgroundColor`/`background`/`color`.

## Shapes

Set with `shape:`. Valid keywords (lowercase, unquoted):

```
rectangle (default), square, page, parallelogram, document, cylinder, queue, package,
step, callout, stored_data, person, diamond, oval, circle, hexagon, cloud, image,
sql_table, class, code, text, sequence_diagram
```

```d2
db: Database { shape: cylinder }
q: Job Queue { shape: queue }
user: End User { shape: person }
```

## Classes & variables

Define reusable style bundles once, apply with `class:`. Define values once in `vars`, read
with `${...}`:

```d2
vars: {
  primary: "#1565c0"
}
classes: {
  external: {
    style.fill: "#f5f5f5"
    style.stroke-dash: 3
  }
  service: {
    shape: rectangle
    style.fill: ${primary}
  }
}
client: CLI Client { class: external }
api: API { class: service }
client -> api
```

## Direction

Top-level `direction` controls layout flow: `up`, `down`, `left`, `right`.

```d2
direction: right
a -> b -> c
```

## Diagram kinds this skill emits

### Structural (topology / build DAG / decomposition) — `d2:structural`

Plain containers + connections, usually with `direction` and a `class` for external nodes:

```d2
direction: right
classes: {
  external: { style.fill: "#f5f5f5"; style.stroke-dash: 3 }
}
client: CLI Client { class: external }
core: Core {
  parser: Parser
  planner: Planner
  executor: Executor
  parser -> planner -> executor
}
storage: Storage {
  cache: Cache
  db: Database { shape: cylinder }
}
client -> core.parser: command
core.executor -> storage.cache: read/write
storage.cache -> storage.db: miss
```

### Sequence — `d2:sequence` (Behavior's usual shape)

Set `shape: sequence_diagram` at the **top of the diagram (or layer)**. Order of statements
is the order of messages. Self-messages and `group`s and a free-floating `note` are allowed:

```d2
shape: sequence_diagram
user: User
api: API
db: Database
group happy path: {
  user -> api: request
  api -> db: query
  db -> api: rows
}
api -> api: validate          # self-message
note: response is cached for 60s
api -> user: response
```

### Flow (pipeline / data flow / dev loop) — `d2:flow`

A directed flow of stages — ordinary nodes and edges with `direction`:

```d2
direction: right
src: Source
parse: Parse
transform: Transform
sink: Sink
src -> parse -> transform -> sink
```

### ER / schema — `d2:er`

`shape: sql_table`; each row is `column: type`, with optional `{constraint: primary_key}` or
`{constraint: foreign_key}`. Foreign keys are edges between `table.column`s:

```d2
users: {
  shape: sql_table
  id: int { constraint: primary_key }
  name: varchar
  email: varchar
}
posts: {
  shape: sql_table
  id: int { constraint: primary_key }
  user_id: int { constraint: foreign_key }
  title: varchar
}
users.id -> posts.user_id
```

### State — `d2:state`

A state machine is just labeled transitions between states:

```d2
idle -> loading: fetch
loading -> done: success
loading -> error: failure
error -> idle: retry
```

## Multi-scenario in one file (boards / layers)

When Behavior has more than one scenario, put each in a `layers:` board so they share one
file. Each layer is an independent diagram and may set its own `shape`:

```d2
layers: {
  request_path: {
    shape: sequence_diagram
    user: User
    api: API
    queue: Queue
    user -> api: POST /job
    api -> queue: enqueue
    api -> user: 202 Accepted
  }
  failure_path: {
    shape: sequence_diagram
    worker: Worker
    queue: Queue
    worker -> queue: nack
    queue -> queue: retry with backoff
  }
}
```

## Markdown, code, and prose labels

Use a **block string** opened with `|<tag>` and closed with `|`. `|md` for markdown, a
language tag (`|go`, `|python`, …) for code. This is the only correct way to embed
multi-line/markdown text — a plain `"# Heading\n..."` string will **not** render as markdown.

```d2
explanation: |md
  # Title
  - point one
  - point two
|
snippet: |go
  func main() {
    fmt.Println("hi")
  }
|
explanation -> snippet
```

## Positioning a legend / caption: `near`

`near` accepts another shape's absolute path **or** one of exactly these constants:
`top-left`, `top-center`, `top-right`, `center-left`, `center-right`, `bottom-left`,
`bottom-center`, `bottom-right`. Anything else (e.g. `top`, `outside-top-center`) is a hard
compile error.

```d2
legend: |md
  **Legend**: dashed = external
| { near: bottom-center }
```

## Common compile errors & gotchas

Ordered roughly by how often they bite an agent:

1. **Bare nested reference** — `handler -> db` when `handler` lives in `api`. Compiles, but
   creates a stray top-level `handler`. Always use the dotted path: `api.handler -> db`.
2. **Invalid style keyword** — *hard error* (`invalid style keyword`). Only use the keys
   listed under Styling; it is `style.fill`, never `backgroundColor`/`color`/`background`.
3. **Reserved keyword in an edge** — *hard error* (`reserved keywords are prohibited in
   edges`). Don't name nodes `shape`, `style`, `class`, `direction`, `near`, `icon`, `label`,
   `grid-rows`, etc.; rename to a domain term.
4. **Bad `near` value** — *hard error*. Use only the eight constants above or a shape path.
5. **Markdown as a quoted string** — `"# Heading"` renders literally. Use a `|md … |` block.
6. **Block string not closed** — every `|md`/`|go` must be terminated by a `|` on its own.
7. **Chained-edge label spreads** — `a -> b -> c: x` labels *both* hops. Split the chain if
   you want one label.
8. **Duplicate connections are additive** — writing `a -> b` twice draws two edges; it does
   not "update" the first. Declare each edge once.
9. **Undeclared node typo** — referencing a misspelled id silently invents a node rather than
   erroring. Declare nodes up front so the diagram matches intent.
10. **Strings that need quotes** — a *label* (after the first `:`) rarely needs quoting, but a
    standalone value containing `{`, `}`, `|`, `#`, or a leading/trailing space should be wrapped
    in `"..."`; escape inner double quotes with `\"`.
11. **`sql_table` / `class` styling** — on these shapes `style.fill` colors the header and
    `style.stroke` colors the body, not the obvious way round. Set them deliberately.

## When a render still fails

Read the actual `d2` error — it gives `file:line:col` and a precise message (e.g. `invalid
style keyword: "backgroundColor"`). Map it to the matching item above, fix that one thing,
and re-render. Do not rewrite the whole file; the compiler points you at the exact token.
