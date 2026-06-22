# Situational View Registry

Read this during **Phase 0 (survey & triage)**. It defines the situational views, the
algorithm for choosing which (if any) to promote, and a per-view contract for each. The
contracts double as the brief for the situational agents spawned in Phase 1.

## Why this exists

The spine — Structure / Behavior / Rationale — answers three questions every project has:
*what are the parts*, *what happens when it runs*, *why is it shaped this way*. Situational
views exist to cover complexity the spine **structurally cannot show**: where the system
runs, how it is built, how its data is shaped, how it performs, what external constraints
bind it. A situational view earns its place only when the project's difficulty concentrates
in *its* dimension. For many projects, none do — and the spine alone is a complete intro.

The job of triage is not "draw everything that exists." It is "find the ≤2 dimensions where
this particular project is hard, and that the spine will miss."

## Artifact-type vocabulary

Every view routes to exactly one artifact type. This is the lesson that the spine's own
members and the situational views all share: **a perspective does not have to be a diagram.**
Route to what the perspective actually wants.

| Type | When it fits | Tooling |
|---|---|---|
| `d2:structural` | static boxes-and-arrows: topology, build DAG, API surface | D2 |
| `d2:flow` | data or control moving through stages | D2 |
| `d2:er` | entities and their relationships | D2 |
| `d2:state` | a state space and its transitions | D2 |
| `d2:sequence` | ordered interaction over time (rare for situational; usually Behavior) | D2 |
| `chart` | a quantity varying over a parameter (benchmarks) | plotting lib / chart artifact — **not D2** |
| `table` | structured reference rows (spec sheets, command refs, API tables) | markdown table |
| `prose` | reference text when neither diagram nor table fits | markdown (Diátaxis "reference") |

If you are about to force a benchmark into a diagram or a spec sheet into boxes, stop — the
artifact type is telling you something about the perspective.

Any view whose artifact type is one of the `d2:*` rows above emits a `.d2` file. Its Phase 1
agent **must read `references/d2-syntax.md` before writing that file** and follow its patterns,
so the diagram compiles on the first render — the same self-contained D2 reference the
Structure and Behavior agents use. Phase 2 renders every `.d2` and a malformed file fails there.

## The triage algorithm

Run this once, in Phase 0, against the project brief.

1. **Detect.** For each view below, evaluate its *detection signals* against the brief.
   Mark each view fired / not-fired. This step is mechanical — it is about what exists in
   the repo.

2. **Filter for load-bearing.** For each fired view, apply two judgments:
   - its **Skip when** test (per-view, below) — does a fired trigger here still correspond
     to something trivial?
   - the **non-redundancy** question — does this view reveal complexity that Structure,
     Behavior, and Rationale would *not* already surface? A build graph that merely restates
     the module structure is redundant; drop it.
   Drop any view that fails either. This step is contextual — it is about whether the view
   carries comprehension value for *this* project.

3. **Rank, with explicit tie-breakers.** Order the survivors by the primary criterion; when
   two are close enough that the ≤2 cap forces a choice between them, apply the tie-breakers
   in order:
   - **Primary — where the difficulty concentrates.** How much of what makes this project
     hard to understand lives in that dimension and nowhere the spine looks. The view that
     hides the most ranks highest.
   - **Tie-break 1 — fills a blank, not a duplicate.** Prefer the view with *no adequate
     existing artifact in the repo*. A view that largely reproduces something the project
     already ships (a hardware table already in `docs/`, an architecture diagram in the
     README) loses to one that fills a blank — the spine plus existing docs already cover the
     duplicate, so the situational budget should buy something new.
   - **Tie-break 2 — comprehension over operation.** When the intro's purpose is
     understanding the design (the default), prefer a view that explains *how the system is
     built or shaped* over one that mainly serves *deployment / operations* — unless the ops
     dimension is itself the project's defining difficulty. Soft heuristic, not a hard rule: a
     runbook-style view can still win when running the thing is genuinely the hard part.

4. **Promote the top ≤2.** Fewer is fine. **Zero is a common and correct answer** for
   simple projects. Record each promoted view and its **single** artifact type, and pass them
   to Phase 1. One artifact per view — if a view seems to want two, either its primary type is
   wrong or the second artifact is really a separate view competing for this same ≤2 budget.
   **When you promote a view over a close rival, record one line in the brief naming the rival
   and why it lost** (which tie-breaker decided it) — so the call is auditable and a reviewer
   can challenge it.

The ranking step is the crux of auto-adapt. The same person's two projects will promote
different views, because complexity sits in different places. Do not anchor on what is
visually impressive; anchor on what a newcomer would otherwise get stuck on.

### Worked examples (reason-alongs, not a lookup table)

These show the *reasoning*, not a set of answers to copy. **If your project resembles one of
these, treat the resemblance as a prompt to re-run the ranking from your own project's
evidence — not as permission to inherit the example's promoted set.** A project that looks
like the embedded example below can still land on a different pair once the tie-breakers
apply (e.g. a hardware-reference view already living in `docs/` is knocked out on Tie-break 1,
even though its trigger fired).

- **Distributed embedded system** (multiple compute nodes, cross-compiled, networked):
  build (cross-compilation + multi-package link order is genuinely hard and invisible in the
  module structure) and topology (where each node runs and how they connect is the spine's
  blind spot) both fire, both clear load-bearing, both rank high → **promote build +
  topology.** Data-model does not fire; benchmark does not fire.
- **Backtesting / data-analysis project**: data-flow fires and ranks high (the pipeline of
  transforms *is* the project, and Behavior's scenarios only sample it); build is trivial
  (a flat package) → skip; the real "why" load is in methodology, which lives in Rationale,
  not a situational view → **promote data-flow, and likely nothing else.**
- **Single-binary CLI tool**: nothing fires meaningfully. Build is one package, no network,
  no DB, no pipeline → **promote nothing.** The spine is the whole intro. This is success,
  not a gap.

If your triage promotes the *wrong* views on a project you know well, the registry's
detection signals or load-bearing tests need tuning — that is the first thing to fix.

---

## The views

Each contract is also the brief for that view's Phase 1 agent: read **Reads / Produces /
Watch out for** before spawning it.

### Build / dependency graph
- **Artifact type:** `d2:structural` (a build DAG)
- **Detection signals:** a multi-package build; a non-trivial build system (colcon, Cargo
  workspace, Bazel, CMake across multiple targets, a vendoring manifest like `*.repos`);
  produced artifacts that link against each other; cross-compilation.
- **Skip when:** a single flat package with one compile unit; the build is `pip install -e .`
  or equivalent with nothing to sequence.
- **Reads:** *build* manifests — `CMakeLists.txt`, `package.xml`, `Cargo.toml`/workspace,
  `BUILD` files, vendoring/lockfiles, CI build steps. **Not** application import statements.
- **Produces:** `build.d2` — packages/targets as nodes, build/link dependencies as edges,
  showing compile order and what artifact each step produces.
- **Watch out for:** the single most common failure in existing tools — drawing the
  **runtime import graph** ("module A imports module B") and calling it the build graph. The
  build graph is about *compile and link order and artifact production*, which is a different
  graph and is exactly the part the spine never shows. If your output looks like the module
  dependency diagram, you drew the wrong thing.

### Deployment / network topology
- **Artifact type:** `d2:structural` (deployment view)
- **Detection signals:** more than one host/process/container; orchestration or network
  config present — Kubernetes manifests, Docker Compose, Terraform, systemd units spanning
  nodes, an AP/networking setup, service meshes, reverse proxies.
- **Skip when:** a single process on a single host with no network surface; deployment is
  "run the binary."
- **Reads:** infrastructure and network config; deployment scripts; service definitions;
  port/address/interface configuration.
- **Produces:** `topology.d2` — physical/runtime nodes (hosts, containers, devices) as
  nodes, network links and protocols as edges, with addresses/ports where they aid
  understanding.
- **Watch out for:** drawing the *logical* component structure (that is Structure's job).
  This view is about *where things physically run and how they reach each other* — the
  physical view in 4+1 terms, not the logical one.

### Devloops (developer workflow)
- **Artifact type:** `d2:flow` (the dev cycle) — or a `table` of stages-and-commands if the
  loop is more list-like than branching. Pick one (one artifact per view).
- **Detection signals:** a meaningful CI/CD pipeline; a non-trivial local dev loop (a
  Makefile/justfile with many targets, dev containers, a test/lint/format toolchain, release
  automation).
- **Skip when:** the workflow is "edit, run one test command" — there is no loop to draw.
- **Reads:** CI/CD config, `Makefile`/`justfile`/task runners, dev-container/setup scripts,
  contribution docs, release scripts.
- **Produces:** `devloops.d2` — the developer's cycle as a flow (edit → build → test → lint
  → integrate → release), annotated with the command for each stage. (If you chose the table
  form, `devloops.md` instead — one artifact, not both.)
- **Watch out for:** this perspective has **no classical-framework home** (the C4/4+1/arc42
  models predate DevOps), so there is no template to lean on — you are mapping the process
  *around* the artifact, not the artifact. Keep it about what a contributor actually does,
  not about CI infrastructure internals.

### Data model / schema
- **Artifact type:** `d2:er`
- **Detection signals:** a database schema, ORM/model definitions, migrations, or a dominant
  persistent data structure the whole system revolves around.
- **Skip when:** data is incidental — a couple of config structs, no persistence, no
  schema worth a diagram.
- **Reads:** schema files, ORM models, migration history, type definitions for core
  entities.
- **Produces:** `data-model.d2` — entities as nodes, relationships (cardinality, foreign
  keys) as edges.
- **Watch out for:** dumping every table including join/audit/log tables. Show the entities
  that carry the domain; omit plumbing.

### Data flow / pipeline
- **Artifact type:** `d2:flow`
- **Detection signals:** an ETL/streaming/message-passing pipeline is the project's spine;
  data is transformed through a series of stages; the value is in the transformation chain.
- **Skip when:** there is no meaningful pipeline — data flow is fully captured by one of
  Behavior's scenarios already.
- **Reads:** pipeline/stage wiring, transform definitions, queue/topic/stream configuration,
  input and output boundaries.
- **Produces:** `data-flow.d2` — sources, transform stages, sinks as a flow, with what
  changes at each stage.
- **Watch out for:** redrawing a Behavior sequence diagram. Behavior shows *who calls whom
  in what order*; data-flow shows *how data is shaped as it moves*. If the two would be
  identical, you do not need this view.

### Interface / API surface
- **Artifact type:** `table` for most APIs, or `d2:structural` for a layered/composed API —
  choose the one that fits (one artifact per view).
- **Detection signals:** the project's *product is its interface* — a library, a service
  with documented endpoints, a protocol, a plugin/extension point. Things others build on
  top of.
- **Skip when:** the project is a leaf application with no public surface meant for external
  consumers.
- **Reads:** public headers / exported symbols, route definitions, published message/IDL
  schemas, plugin interfaces, the documented API.
- **Produces:** `api-surface.md` (a table of entry points, signatures, and purpose) or
  `api-surface.d2` (layered surface) — whichever fits the shape.
- **Watch out for:** documenting internals. This view is the *contract offered to the
  outside*, not the implementation behind it. For a substrate/platform project this is often
  the single most important situational view, because the surface *is* the point.

### Performance / benchmark
- **Artifact type:** `chart` (or `table`) — **never D2**
- **Detection signals:** a `bench/` directory or benchmark results exist, *and* performance
  is a stated concern of the project.
- **Skip when:** no benchmarks exist, or performance is not load-bearing to understanding
  the design.
- **Reads:** benchmark results/artifacts, performance budgets or targets in docs.
- **Produces:** `benchmark.md` embedding a chart (quantity vs. varying parameter) or a
  results table.
- **Watch out for:** trying to make this a diagram. A benchmark is quantitative data over a
  parameter — it wants a chart or a table. Forcing it into boxes-and-arrows loses the whole
  point. This is the clearest case for artifact-type routing.

### Spec / hardware / protocol reference
- **Artifact type:** `table` or `prose`
- **Detection signals:** datasheets, hardware references, or protocol/standard specs are
  load-bearing — the design is shaped by external constraints a reader must know.
- **Skip when:** no external spec constrains the design in a way the reader must hold.
- **Reads:** datasheets, hardware/protocol reference docs, constraint tables, pin/register
  maps.
- **Produces:** `spec-reference.md` — a table or reference prose capturing the constraints
  that bind the design (clock budgets, pin assignments, protocol limits, register maps).
- **Watch out for:** reproducing the entire datasheet. Capture only the constraints that
  *explain or bound the design* — the things that, if a reader didn't know them, would make
  the design look arbitrary. This pairs naturally with Rationale.

---

## Adding a view

The registry is meant to grow. To add a view, write a contract with the same fields:
**Artifact type / Detection signals / Skip when / Reads / Produces / Watch out for.** Keep
the discipline that made the existing entries work:

- **Pick the artifact type from the vocabulary first**, before deciding the contents — it
  forces you to ask whether this perspective is even a diagram.
- **Separate detection from load-bearing.** "Detection signals" is mechanical (what exists);
  "Skip when" plus non-redundancy is the judgment (whether it matters here). A view with no
  honest "Skip when" is a view that will produce noise.
- **Name the trap in "Watch out for."** Every view has a characteristic way of collapsing
  into a neighbor (build → import graph, data-flow → behavior, topology → logical
  structure). State it, so the agent avoids it.

### Worked example — adding a State machine / lifecycle view

For domains with significant stateful behavior (a flight controller's arming/flight modes, a
connection lifecycle, an order state machine), the spine misses the *state space itself* —
Behavior shows scenarios *through* states, not the full set of states and legal transitions.

- **Artifact type:** `d2:state`
- **Detection signals:** an explicit state machine, mode/lifecycle enum with guarded
  transitions, or a protocol with defined states.
- **Skip when:** state is trivial (a boolean flag) or fully evident from a Behavior scenario.
- **Reads:** state/mode definitions, transition guards, the code that gates transitions.
- **Produces:** `lifecycle.d2` — states as nodes, legal transitions (with triggers/guards)
  as edges.
- **Watch out for:** overlapping with Behavior. Behavior is "what happens in scenario X";
  this is "what states exist and how you can legally move between them." Include it only when
  the state space is large enough that the transition rules are themselves a source of
  difficulty.

That is the pattern: find a dimension where real project complexity hides from the spine,
give it an honest trigger and an honest skip, route it to the artifact type it actually
wants, and name the trap.
