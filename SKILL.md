---
name: project-intro
description: >-
  Generate a multi-perspective introduction to a software project — a small set of
  static files (D2 diagrams + a glue markdown) that let a reader grasp a codebase's
  design with minimal friction, for onboarding or for presenting the project to others.
  Produces three core views — Structure (what the parts are), Behavior (what happens when
  it runs), and Rationale (why it's shaped that way) — plus at most two situational views
  promoted only when the project's complexity demands them. Use this skill whenever the
  user wants to "explain", "introduce", "document the architecture of", "onboard someone
  to", "map out", "give a tour of", or "present" a codebase or repository, even if they
  don't say the word "diagram". Prefer this over ad-hoc diagram generation: it covers a
  project systematically instead of drawing whatever happens to be salient.
---

# Project Intro

Produce a compact, multi-perspective introduction to a software project: a handful of
static files that a newcomer can read top-to-bottom and come away understanding the
design, and that a presenter can walk an audience through.

The output is deliberately small. Comprehension comes from a few well-chosen views, not
from an exhaustive atlas. Resist the urge to diagram everything.

## What this produces

A single output directory (default `docs/intro/`) containing:

- `intro.md` — the entry point. Orients the reader, walks the diagrams in comprehension
  order, and hands off to the real code entrypoints.
- `structure.d2` + `structure.svg` — the designed decomposition.
- `behavior.d2` + `behavior.svg` — the 1–3 load-bearing runtime scenarios.
- `rationale.md` — the why, with every claim marked as documented or inferred.
- **0–2 situational files** — promoted only when the project earns them (see Phase 0).
  Each may be a D2 diagram, a chart, a table, or reference prose, depending on what the
  perspective actually wants.

Total: 3 core views + ≤2 situational + 1 glue file. If you find yourself producing more,
the triage in Phase 0 failed — stop and reconsider what is actually load-bearing.

## The spine: Structure / Behavior / Rationale

These three are not arbitrary. They are the minimal set that lets someone *grasp a design*,
because they answer three irreducible questions:

- **Structure** — what are the parts, and how are they arranged? The *designed*
  decomposition: components, boundaries, dependencies. Not the file tree, not the runtime
  instantiation — the conceptual shape the architect holds in their head.
- **Behavior** — what happens when it runs? The execution-time slice: how the parts
  interact to do the project's defining job(s).
- **Rationale** — why is it shaped this way? You cannot derive "why" from "what". Without
  rationale a reader can't tell load-bearing decisions from incidental ones, and will
  confidently "fix" what was deliberate.

Everything else (build graphs, network topology, data models, benchmarks, spec sheets) is
*situational* — load-bearing for some projects, noise for others. The spine is always-on;
situational views are promoted by Phase 0, never hardcoded.

## Pipeline overview

Three phases. The trio does **not** run as a flat three-way parallel, because Rationale is
downstream: "why this boundary" is commentary on a boundary that Structure must surface
first.

```
Phase 0  survey + triage        (1 read-only agent)
              │  project brief + promoted situational views (≤2)
              ▼
Phase 1  fan out the views
         ├─ Structure  ┐
         ├─ Behavior   ├─ parallel, one message   (read-only agents)
         └─ situational┘
              │  their outputs seed →
         └─ Rationale                              (read-only agent, runs after)
              │  all view summaries
              ▼
Phase 2  glue + verify          (orchestrator / main thread)
              ▼
         intro.md  +  rendered .svg  +  cross-check
```

## Phase 0 — Survey & triage

This phase is the heart of "auto-adapt". A fixed trio is easy; deciding *which extras a
given project needs* is the hard part, and it must happen before the fan-out so the deep
agents are seeded, not guessing.

Spawn **one read-only `Explore` agent** to survey the repo and produce a short **project
brief**: primary languages, build system(s), repo shape (single package / monorepo /
polyrepo), entrypoints, rough size, and the presence of any signals in the situational
registry below.

Then make one decision: **which situational views, if any, to promote — maximum two.**
Promote a view only when its trigger fires *and* it is load-bearing for understanding this
project. A network topology view is essential for a distributed system and pointless for a
CLI tool. When two candidates are close and the ≤2 cap forces a choice, the registry's
**ranked tie-breakers** decide it (fills-a-blank beats duplicates-an-existing-doc;
comprehension beats operations) and the losing rival is recorded in the brief — and beware
letting a worked example that *resembles* your project hand you its answer instead of
re-deriving. When in doubt, promote nothing; the spine alone is a complete introduction.

Pass to Phase 1: the project brief, the chosen output directory, and the list of promoted
views with their artifact types.

The starter registry is in `references/situational-registry.md`. Read it during this phase.
Its summary:

| View | Trigger (fires when…) | Artifact type | Reads |
|---|---|---|---|
| Deployment / network topology | >1 host, or network/orchestration config present (k8s, compose, terraform, hostapd, systemd units across nodes) | D2 structural (deployment) | infra & network config |
| Build / dependency graph | multi-package build, or non-trivial build system (colcon, cargo workspace, bazel, multiple compile units / linked artifacts) | D2 structural (build DAG) | build manifests |
| Data model / schema | DB schema, ORM models, or a dominant persistent data structure | D2 ER | schema / model files |
| Data flow / pipeline | ETL, streaming, or message-passing pipeline is the project's spine | D2 flow | pipeline wiring |
| Performance / benchmark | a `bench/` dir or results artifacts exist and perf is a stated concern | **chart or table, not a diagram** | benchmark results |
| Spec / hardware reference | datasheets or hardware/protocol references are load-bearing | **table or reference prose, not a diagram** | spec docs |

The last two rows carry the key lesson: **a perspective does not have to be a diagram.**
A benchmark wants a chart; a spec sheet wants a table. Route each promoted view to the
artifact type that fits it, not to D2 by default.

## Phase 1 — Fan out the views

Spawn the core agents. Use **read-only `Explore` agents** — they cannot edit the repo while
mapping it, which is the right safety posture for a tool pointed at arbitrary codebases.

**Step 1 — parallel fan-out (one message, multiple `Agent` calls):**
spawn Structure, Behavior, and each promoted situational view *together*. They are
independent investigations of the same tree; running them in parallel is both faster and
keeps each in its own context window so they don't dilute each other.

**Step 2 — Rationale, seeded:** after the parallel batch returns, spawn the Rationale agent
with the Structure and Behavior outputs included in its prompt. Rationale comments on the
decomposition and the scenarios; it needs to see them.

Each agent's full contract lives in `references/`. Read the relevant contract before
spawning that agent. In brief, each agent:

- has a tight scope (the reads/produces/artifact split in its contract — this is what stops
  the three views from collapsing into three pictures of the same import graph);
- **writes its artifact files directly** to the output directory;
- **returns a structured summary** to the orchestrator: what it produced, its node/element
  inventory (needed for the Phase 2 cross-check), key findings, and open questions. The
  orchestrator works from these summaries rather than re-reading every file.

Agent contracts:

- `references/structure-agent.md` — emits the *designed* decomposition, not the file tree.
- `references/behavior-agent.md` — emits **1–3** defining scenarios, not every flow.
- `references/rationale-agent.md` — emits prose-first, with mandatory provenance tags.
- `references/situational-registry.md` — per-view contracts for promoted views.

### The Rationale provenance rule (non-negotiable)

Rationale is where fabrication is most tempting and least detectable. A confidently invented
"we chose X for latency" is worse than silence, because the reader has no way to know it was
guessed. So the contract is hard, and the orchestrator enforces it on the returned file:
**every rationale claim is tagged `[documented]` or `[inferred]`.** Documented claims cite
their source (an ADR, a commit message, a design doc, a "why" comment). Inferred claims are
explicitly the agent's reading, not the project's stated reason. If a "why" is not
recoverable, the agent says so rather than inventing one. Reject a `rationale.md` that
contains untagged causal claims.

## Phase 2 — Glue & verify

The orchestrator (main thread) does this itself, because it is the only context that has
seen all the pieces.

**Write `intro.md`.** This is the entry point the reader starts from. Structure it as:

1. **Orientation** — three sentences: what this project is, what problem it solves, what
   shape it has. No diagrams yet.
2. **The views, in comprehension order** — Structure → Behavior → Rationale → situational.
   This order is not cosmetic; it is the sequence in which understanding actually builds:
   the map first, then the map moving, then why the map looks like that. For each view:
   embed/link the artifact, a short paragraph of what it shows, and a "what to notice" line
   pointing at the one or two things that matter most.
3. **Entrypoints** — hand off to the real code: where to start reading, the key files, how
   to run it. The intro's job is to get the reader to the point where the code itself
   becomes legible.

**Run the adversarial cross-check.** The highest-signal hallucination tell is a Behavior
diagram referencing components that don't exist in the Structure. The Behavior agent returns
its participants split three ways: **internal components** (each meant to map to a Structure
component), **external actors** (users, external systems, hardware), and **data artifacts**
(data structures / messages that flow through but are not actors). Verify that **every
*internal component* participant corresponds to a component in `structure.d2`** — exempt both
the external actors and the data artifacts, which legitimately have no structural home (a
sequence opening with "Ground Station", or one passing a "frame report" record, is not an
orphan). Match semantically, not by exact string: the agents run in parallel and may name the same component
slightly differently, so a genuine orphan is an internal *component* participant with *no
plausible* Structure match, not merely a name mismatch. Flag genuine orphans. This is cheap and catches the
most damaging class of error. Do it in the main thread, or spawn one more read-only `Explore`
agent if the inventories are large.

**Render — the hard gate.** Every `.d2` must compile to `.svg` before it ships; the `d2`
compiler is ground truth, so make it the gate rather than trusting the source by eye. For
each `.d2` file, run the render-verify-fix loop until it succeeds:

1. Run `d2 <file>.d2 <file>.svg`.
2. If it exits 0, the file is good — move on.
3. If it fails, read the actual compiler error (it reports `file:line:col` and a precise
   message, e.g. `invalid style keyword: "backgroundColor"`). Map that message to the matching
   entry in the **Common compile errors & gotchas** section of `references/d2-syntax.md`, fix
   that one thing, and **re-render**. Don't rewrite the whole file — the error points at the
   exact token.
4. Repeat until the render exits 0.

Do not ship a `.d2` that has not rendered to `.svg`. This is the step that makes
agent-written D2 reliable: prevention (the agents read the cheat sheet before writing) plus
this compiler-backed gate together eliminate broken diagrams from the output.

## Invocation & outputs

```
/project-intro [--scope=<subdir>] [--depth=quick|deep] [--out=docs/intro/]
```

- `--scope` — restrict to a subdirectory. For a polyrepo, run per-repo for component-level
  intros, or at the workspace root for the system-level one. Defaults to the repo root.
- `--depth` — `quick` keeps agents shallow (good for a fast tour); `deep` lets them
  investigate thoroughly. Defaults to `deep`.
- `--out` — output directory. Defaults to `docs/intro/`.

**Prerequisite:** the `d2` CLI must be installed for rendering. D2 syntax correctness is
self-contained in this skill: `references/d2-syntax.md` is a compact, agent-optimized cheat
sheet (every example verified against the compiler) that the diagram-producing agents read
before writing any `.d2`, and that Phase 2 consults when fixing a failed render. No external
D2 skill is required.

## Subagent orchestration notes

**Default — `Agent` / `Explore` fan-out.** The pipeline above maps directly onto Claude
Code's `Agent` tool: Phase 0 is one `Explore`, Phase 1 is a parallel batch of `Explore`
calls followed by one more, Phase 2 is the orchestrator. `Explore` is read-only by design,
which is exactly what a repo-mapping tool should be. This is the recommended path: ~4–6
agents, predictable cost.

**Upgrade — `Workflow` / "ultracode".** Because the pipeline is fixed and deterministic
(survey → fan-out → rationale → glue → verify), it is a clean `Workflow` candidate when you
want reproducibility across many repos and the cross-check formalized as a verification
stage. This is the heavier, opt-in path — worth it for running across a whole polyrepo,
overkill for a single package. Build and validate the `Agent` version first; graduate to a
`Workflow` only once the per-agent contracts are stable.

## Design invariants (do not drift from these)

- The spine is **Structure / Behavior / Rationale** — always all three, never fewer.
- Situational views are **≤2**, promoted by Phase 0 triage, never hardcoded.
- **One artifact per promoted view.** If a view seems to need a second artifact, either the
  primary type is wrong, or the companion is really a separate view competing for the ≤2
  budget — decide, don't sneak in extra files.
- **Not every view is a diagram.** Route each to its fitting artifact type.
- Behavior is **1–3 scenarios**, not a behavioral atlas.
- Structure is the **designed decomposition**, not the directory listing.
- Rationale is **prose-first** and **provenance-tagged**; untagged causal claims are
  rejected.
- `intro.md` walks views in **comprehension order**: Structure → Behavior → Rationale →
  situational.
- Every *internal component* Behavior participant must map to a Structure component
  (cross-check); external actors and data artifacts are exempt. When a participant's kind is
  ambiguous, default to component (the checked path).
- Every `.d2` must render to `.svg` before shipping.

## References

Read the relevant file at the point in the pipeline noted below.

- `references/situational-registry.md` — the triage algorithm, artifact-type vocabulary, and
  per-view contracts. Read during **Phase 0**.
- `references/structure-agent.md` — Structure agent contract. Read before spawning it in
  **Phase 1**.
- `references/behavior-agent.md` — Behavior agent contract. Read before spawning it in
  **Phase 1**.
- `references/rationale-agent.md` — Rationale agent contract. Read before spawning it in
  **Phase 1** (after Structure and Behavior return).
- `references/d2-syntax.md` — the self-contained D2 syntax cheat sheet. Read in **Phase 1**
  before writing any `.d2` (by the Structure, Behavior, and any `d2:*` situational agents),
  and in **Phase 2** when fixing a failed render.
