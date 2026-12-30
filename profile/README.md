<div align="center">

<sub>道場一 · DOJO-1 · 2026</sub>

# ◯ rDojo · DOJO-1

**proofs you can rebuild · systems that can disagree with themselves**

間 · ma
leave enough space for reality to answer

PROOF ⟷ GEOMETRY ⟷ SYSTEMS ⟷ DOUBT

<sub>静けさ · adversarial clarity · geometric systems · explicit remainder</sub>

</div>

Awe opens attention. Measurement keeps it honest.

Dojo-1 is an independent research surface for AI systems, formal mathematics, geometric computation, semantic infrastructure, and adversarial verification.

The name is intentional: a dojo is a place to practice under resistance, not a place to declare victory.

We build things that can generate. Then we build the machinery that can tell them no.

question → construct → measure → attack → correct → preserve the survivor → repeat

<details>
<summary><strong>01 · orientation / 方位</strong></summary>

<br>

The working programme is braided from four fibers:

formal verification — proof kernels, Lean, certificates, exact interfaces;

empirical computation — benchmarks, fuzzers, matched controls, scaling, reproducibility;

conceptual geometry — bundles, holonomy, hyperbolic and hypercomplex operator languages;

correction / demotion — failed claims remain visible instead of being edited out of history.

The fourth fiber governs the other three.

Private experimental branches inform the direction of the programme, but private work is not public evidence merely because it is summarized here. This profile links only deliberate public surfaces.

</details>

## 地図 · the research manifold

```mermaid
flowchart TB
    D(("◯  DOJO-1<br/>間 · MA"))

    D --> V["証 · VERIFY<br/>adversarial epistemics"]
    D --> G["幾 · GEOMETRY<br/>manifolds · bundles · operators"]
    D --> C["文 · CONTEXT<br/>meaning · provenance · memory"]
    D --> E["環 · ECOLOGIES<br/>agents · recursion · runtimes"]

    V --> DTM["doubt-the-machine<br/>claim → test → revert"]
    V --> LSAT["λSAT<br/>certified solver middleware"]

    G --> IGB["IGBundle-LLM<br/>geometric adaptation"]
    G --> CL["connection_laplacian_lean<br/>formal spectral graph theory"]

    C --> TR["Trasgo §1<br/>context codec / semantic kernel"]
    C --> AG["AIGit<br/>semantic version control"]

    E --> NT["NETTRACER<br/>local multi-runtime control"]
    E --> AR["generational-autoresearch<br/>bounded recursive research"]

    TR -. transport .-> G
    AG -. provenance .-> V
    NT -. observability .-> V
    AR -. falsification .-> V
    IGB -. measured geometry .-> V
    LSAT -. structure .-> G

```

One identity. Many coordinate systems.
The graph is not a hierarchy. A project can move between proof, measurement, architecture, and hypothesis as evidence changes.

## 先端 · the living frontier

*Four questions, four laboratories. One discipline of correction.*

| Laboratory | The question | Current evidence boundary |
|---|---|---|
| [tenth-discriminant](https://github.com/Dojo-1/tenth-discriminant) | Can arithmetic and geometry constrain the very same integer determinant? | Scoped Lean theorems; analytic bridges remain open. |
| [JANUS](https://github.com/Dojo-1/JANUS) | Can mathematical dependencies be replayed without changing their meaning or evidence status? | Exact replay prototype; Lean transport laws and reported native Rattle verification. |
| [WEAVE](https://github.com/Dojo-1/WEAVE) | What survives transport through coevolving hypercomplex attention frames? | Differentiable prototypes and matched comparisons; superiority not established. |
| [ORBIT](https://github.com/Dojo-1/Dojo-1-ORBIT) | Can rotor and winding geometry coevolve into a realizable electromagnetic machine? | Simulation and search; current demand and hardware feasibility remain open. |

```mermaid
flowchart LR
    Q(("問い · question"))
    Q --> T["tenth / arithmetic ↔ geometry"]
    Q --> J["JANUS / meaning ↔ execution"]
    Q --> W["WEAVE / state ↔ transport"]
    Q --> O["ORBIT / field ↔ motion"]
    T --> E{"証 · evidence"}
    J --> E
    W --> E
    O --> E
    E -->|"survives"| K["preserve"]
    E -->|"unresolved"| R["余白 · remainder"]
    E -->|"fails"| C["金継ぎ · repair"]
    C --> Q
    R --> Q
```

The connections are research affinities, not established equivalences. Each laboratory owns its own controls and verification boundary.

## 公開 · visible gates

| Surface | What it explores | Evidence posture |
|---|---|---|
| [Dojo-1/doubt-the-machine](https://github.com/Dojo-1/doubt-the-machine) | A compact discipline for verifying AI-assisted claims, code, and decisions | framework + falsifiers + bounded experiments |
| [jesusvilela/connection_laplacian_lean](https://github.com/jesusvilela/connection_laplacian_lean) | Lean 4 formalization of ℤ/2 connection-Laplacian structure on finite graphs | formal / rebuildable |
| [jesusvilela/lambda-sat-solver](https://github.com/jesusvilela/lambda-sat-solver) | Certified SAT middleware plus experiments on the structure of hardness | proof + measurement + scoped hypotheses |
| [jesusvilela/IGBundle-LLM](https://github.com/jesusvilela/IGBundle-LLM) | Information-geometric, fiber-bundle and hyperbolic inductive bias for language models | measured geometry + active hypotheses |
| [jesusvilela/trasgo](https://github.com/jesusvilela/trasgo) | Compact in-context semantic packets, induced protocol behavior, reversible context transport | experimental / measured fixtures |
| [jesusvilela/aigit](https://github.com/jesusvilela/aigit) | Semantic identity, lineage, provenance, and intent-aware diffs beside Git | engineering alpha / deterministic core |
| [jesusvilela/NETTRACER](https://github.com/jesusvilela/NETTRACER) | Local-first routing, observability, replay, and control across multiple AI runtimes | systems prototype |
| [jesusvilela/generational-autoresearch](https://github.com/jesusvilela/generational-autoresearch) | Inheritance, bounded search, ratification, and lineage across autonomous research cycles | experimental research harness |
| [jesusvilela/Topos-Trasgo](https://github.com/jesusvilela/Topos-Trasgo) | On-device categorical / geometric agent architecture and visual research interface | experimental systems surface |


<sub>Repository names are coordinates, not claims of scientific priority. Follow each artifact to its own scope, controls, and reproducibility boundary.</sub>

## 証 · evidence before aura

We use a small evidence lattice across the research programme.

| Mark | Meaning |
|---|---|
| **P** | proved or definitionally closed for the exact typed statement |
| **A** | axiomatized, assumed, or surrogate-dependent |
| **M** | measured under a bounded instrument, dataset, range, and controls |
| **H** | hypothesis, conjecture, theorem target, or open bridge |
| **S** | semantic / architectural / design language |
| **R** | retired, corrected, killed, or superseded interpretation |

beautiful diagram  ≠ theorem
finite benchmark   ≠ asymptotic law
formal build       ≠ intended-world bridge
self-critique      ≠ independent verification
higher dimension   ≠ better intelligence

Promotion is not automatic. A result moves only as far as its evidence allows.

```mermaid
flowchart LR
    Q["question"] --> P["preregister<br/>prediction + kill condition"]
    P --> B["build<br/>instrument + baseline"]
    B --> T["test<br/>matched controls"]
    T --> A["attack<br/>fuzz · negate · reframe"]
    A --> G{"evidence gate"}
    G -->|survives| K["keep<br/>P / A / M"]
    G -->|not enough| H["hold<br/>H / S + remainder"]
    G -->|breaks| R["retire<br/>R + correction ledger"]
    K --> Q
    H --> Q
    R --> Q

```

## 間 · 余白 · 金継ぎ · 改善



Practice

Research meaning

間 · ma

active space

leave room between a claim and its evidence

余白 · yohaku

visible remainder

do not fill unknowns with fluent narrative

金継ぎ · kintsugi

visible repair

preserve corrections, failed routes, and demotions

改善 · kaizen

bounded iteration

improve one axis, measure it, keep rollback cheap

The aesthetic is also an epistemic rule:

quiet enough to see where the claim ends.

## 🜁 the deeper weave

The public repositories are projections of a larger research manifold. Active lanes include:

geometric AI · hyperbolic representation · information geometry · bundles / sheaves · connection Laplacians · holonomy · hypercomplex observability · moving frames

semantic machines · context codecs · section languages · provenance · semantic version control · long-context transport · structured memory · multi-runtime orchestration

formal + adversarial mathematics · Lean · proof kernels · SAT certification · fuzzing · negators · matched nulls · theorem/source boundaries

recursive research systems · agent ecologies · generational search · proposer/verifier/committer separation · causal closure · lineage · rollback · bounded self-improvement experiments

systems frontier · local inference · memory fabrics · compression · heterogeneous substrates · observability · human-controlled research interfaces

These lanes are allowed to meet. They are not allowed to silently become the same claim.

## 未完 · current honest boundary

Dojo-1 is deliberately unfinished.

P vs NP and the Clay Millennium problems remain open.

Hypercomplex and hyperbolic machinery is treated as an operator / representation / observability language unless an experiment or proof earns a stronger statement.

A richer geometry does not imply a faster algorithm, a better model, or a more intelligent system by itself.

Agent, brain, self, identity, memory, cognition, world, and ecology can be useful engineering terms here; their use does not establish consciousness, sentience, or AGI.

Recursive improvement claims must separate endogenous gain from extra compute, data, human labor, time, and other exogenous resources.

Context transport and compression must expose what was lost, approximated, or left unresolved.

A failed experiment is not deleted from the research story. It becomes part of the map.

The desired loop is not:

idea → prettier idea → larger claim

It is:

idea → operator → prediction → control → measurement → correction

## 庭 · where to enter

verify AI work          → Dojo-1/doubt-the-machine
formal mathematics      → jesusvilela/connection_laplacian_lean
certified SAT research  → jesusvilela/lambda-sat-solver
geometric LLM research  → jesusvilela/IGBundle-LLM
context transport       → jesusvilela/trasgo
semantic code lineage   → jesusvilela/aigit
local AI orchestration  → jesusvilela/NETTRACER
recursive research      → jesusvilela/generational-autoresearch

Public research surface: jesusvilela.github.io
Research source graph: Dojo-1 + jesusvilela

<div align="center">

◯

美しさは証拠ではない。
Beauty is not evidence.

証拠のない確信より、余白を。
Prefer visible remainder to unsupported certainty.

<br>

DOUBT → MEASURE → TEST → CORRECT → REBUILD

<br>

<sub>the graph may grow · the history may not disappear</sub>

</div>
