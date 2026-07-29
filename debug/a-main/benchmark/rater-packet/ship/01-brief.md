## §1 Rater-facing recruitment brief
**What this is.** A short-term labeling study on open-source microservice benchmarks. You will
review a **capped set of recorded system behaviors** and judge, for each, whether the behavior is a
genuine correctness defect, an intentional/by-design behavior, or not decidable from the available
documentation.

**Who we're looking for.** Software engineers with microservice literacy: comfortable reading
OpenAPI/REST specs, synchronous REST + asynchronous messaging + eventual consistency, and reading
application source (Java and Go). A short screening task (in `eligibility/`) confirms fit.

**Why this matters / what you'll get out of it.** This is deliberate practice at a skill senior
engineers use constantly and rarely get to practice in isolation: given a real multi-service codebase
and its own spec, decide from evidence alone whether an observed behavior is a bug, a deliberate
design choice, or genuinely undocumented — instead of guessing. You will work through durable-write
semantics, async/eventually-consistent completion bounds, and partial-write atomicity across several
different open-source microservice systems (a train-ticket booking platform, an e-commerce storefront,
a checkout/shipping pipeline, and more) — the same systems widely used as reference benchmarks in
distributed-systems and software-testing research. Your labels and rationales become part of an open
research artifact that other researchers and engineers will build on.

**The task, per case.** You are given (a) the system and its exact version, (b) the sequence of API
requests performed, (c) the system's response(s), and (d) the resulting observed durable state. Using
ONLY the **provided, version-pinned** documentation, OpenAPI/spec, and source bundle for that system,
you assign one label (full definitions in §3):
- **genuine defect** — the system acknowledged success but a durable effect it promises did not occur,
 and "it should have persisted/propagated" is derivable from the provided bundle.
- **by-design / benign** — the provided bundle establishes the behavior is acceptable.
- **underspecified** — the intended behavior for what you observed is NOT derivable from the bundle.

**Sole source of truth.** For each case use ONLY the provided version-pinned docs/spec/source bundle for
that system. **Do not consult the upstream or live repository, web search, or any other version** — the
live code may differ from the pinned version each case is bound to, which would make labels
irreproducible. The pinned bundle is the sole source of the norm.

**Time.** ~15–45 minutes per case. You will rate roughly **18 cases** (your administrator confirms
the exact set, and may include a short warm-up set first; they will tell you the total). There is no
"right answer" we are steering toward, and your standing in the study does not depend on which labels
you record.

**What you may consult, and only that:** the provided bundle. We are measuring your independent judgment
from the bundle alone; do not consult tools, traces, other people, or the web.

---

