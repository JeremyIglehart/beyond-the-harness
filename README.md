# Beyond the Harness: Why the Stream Is the Organism

**Jeremy Iglehart** · Co-author: **Karma**
*December 2026 · v1.3.0 · [PDF version](./Beyond%20the%20Harness%20-%20Why%20the%20Stream%20Is%20the%20Organism.pdf)*

---

Most contemporary AI agent architectures share an unspoken assumption: the model session is the organism, and everything else is scaffolding. Frameworks like Hermes, Claude Code, and OpenClaw wrap a synchronous control loop around an active LLM context window, bolting persistence onto the side through Markdown memory files, auto-edited skill documents, cron jobs, and pluggable vector stores. That pattern gets an agent running quickly, yet it bakes a structural fragility into the foundation by mistaking a user-interface convenience — a scrolling chronological chat transcript — for cognitive working memory.

Syzygy and Stratigraph invert that topology. Rather than placing a model inside a harness and trying to teach it how to manage its own memory before the context window fills up, Syzygy removes the harness entirely: the immutable event stream is the resident organism and system of record, while models are stateless visitors called into bounded windows of context to reason and leave. Across typical agent configurations, moving from a session-centric harness to a stream-native architecture shifts five foundational design axes:

| Architectural Axis | Conventional Agent Harnesses | Syzygy + Stratigraph |
|---|---|---|
| **Locus of State & Identity** | Active control loop where the live context window holds working state until compaction fires | Standalone Apache Pulsar log acts as the durable home; stateless models visit on demand via Mind Call |
| **Attention Model** | Expanding session transcript where every turn and tool payload accumulates toward a context cliff | Sessionless, bounded situation windows assembled per turn around semantic salience and immediate causality |
| **Memory & Epistemology** | Mutable files (MEMORY.md, skill docs) and lossy summaries overwritten in place as budgets fill | Append-only interpretations governed by Challenge, Supersede, and Reaffirm over readable prior strata |
| **Write Governance & Depth** | Self-policing prompt nudges asking the active LLM to pause and curate notes mid-task | Code-enforced Writer gating with live 1st-person intent plus asynchronous 3rd-person enrichment strata |
| **Sensing & Portability** | Turn-driven chat and cron loops paired with isolated memory plugins | Continuous JDL L0–L6 multi-modal fusion under L5/L6 Coupling governance, backed by replayable projections |

## Abolishing the Session: Bounded Attention Over Transcript Compaction

In a traditional harness, continuity is bound to a session. Every user message, intermediate reasoning step, and raw tool output gets appended to a growing buffer. As that transcript stretches, recall precision tends to degrade well before reaching the nominal token limit, eventually forcing the harness to compact history through sliding windows, stripped tool payloads, or LLM-generated handoff summaries. Each compaction pass is a one-way loss of resolution: subtle constraints get flattened, raw evidence gets severed from conclusions, and the agent effectively restarts as a slightly diminished clone reading someone else's cliff notes.

Syzygy does not do sessions. A human participant can still look at a familiar chronological thread on a client interface, but that thread is strictly a view rather than the model's execution container. Every Mind Call receives a freshly assembled, bounded situation window containing only the context and meaning most relevant to the current moment. Because continuity lives in the stream rather than inside a vendor's prompt cache or checkpoint weights, swapping between frontier API models and local inference nodes leaves the system's identity intact. Better models step directly into an existing trajectory of meaning instead of starting cold.

## Stratigraphic Meaning vs. Mutable Memory Drift

Harnesses that persist state across sessions typically treat memory as mutable storage — overwriting bounded Markdown files or rewriting procedural skills in place as new habits form. The hidden cost is epistemic amnesia. Once an agent overwrites a belief or hardens a spurious workaround into a skill file, both the prior belief and the evidence that overturned it disappear, leaving no audit trail when behavior drifts.

Stratigraph replaces mutable state with an epistemological rule modeled on geology, layering meaning over time while keeping superseded interpretations and the pressures that challenged them readable underneath. Raw observations sit below the rule until the first act of meaning-making occurs. From that threshold upward, records are append-only interpretations carrying five required fields — **folds** (the events rested upon), **supersedes**, **challenged-by**, **interpreter**, and **meaning** — and beliefs evolve strictly through three explicit verbs:

- **Challenge** — logs a reasoned objection against an interpretation at any layer without mutating current truth while the question remains open.
- **Supersede** — layers a new interpretation over a prior one while naming the challenge that forced the shift, leaving the older stratum intact beneath it.
- **Reaffirm** — closes a challenge when the existing interpretation holds up, recording durable proof that the belief survived scrutiny.

Under this contract, current truth is computed rather than overwritten: a **Conclusion** is a deterministic read-fold of the newest unsuperseded interpretation in a lineage, while **Bedrock** is a conclusion deliberately chosen to build upon and weighted by reaffirmations. Deliberate forgetting remains possible through explicit sealing, which writes a tombstone recording who sealed a reason and when. Because challenges and intent are captured as events happen, observability spans **antemortem** (pressure building before failure), **perimortem** (what was believed at the exact instant of failure), **postmortem** (reading recorded intent rather than excavating it), and **omnimortem** (live system-wide visibility).

To keep live interaction responsive without settling for shallow, rushed boilerplate, meaning capture splits across two labeled passes:

- **First-person why at write time.** Code — rather than model goodwill — guards the door via Writer, requiring an immediate, clock-honest one-line statement of why an event matters to the actor committing it. Nothing waits on the hot path.
- **Third-person synthesis off the hot path.** An asynchronous consolidation loop walks lineages afterward and files new, explicitly post-hoc interpretations that fold earlier turns into deeper situational understanding.

Indexing these enriched interpretations changes what semantic retrieval actually does. Standard RAG over chat transcripts embeds noisy conversational exhaust and matches surface phrasing. Embedding stratigraphic meaning retrieves high-salience significance — functioning much like human memory reconsolidation, except that recalling a memory here lays down compounding new strata rather than degrading the underlying trace. Whenever a model inside a bounded window needs to inspect the raw ground truth behind an abstract memory, it follows the interpretation's folds down the lineage via a tool call to pull the original image, audio segment, or shell output back into active attention.

## Continuous Sensorimotor Fusion vs. Turn-Driven Loops

Even harnesses with messaging gateways and background schedulers remain fundamentally turn-driven: a webhook or cron tick wakes a loop, executes tools, and goes back to sleep. Syzygy adapts JDL data fusion (L0–L6) onto bare-metal Apache Pulsar so every piece of code operates as a peer stream consumer that publishes its results back onto the log.

Layers L0 through L4 act as a continuous, multi-modal sensorimotor body — putting text chat, diarized microphone streams, cameras, physiological vitals, deterministic Folder views, and direct local shell execution (Hands) onto the same event spine, while fast reflexes fire along the action lane at the lowest layer able to pay for them. At the top of the stack, L5 and L6 bind to the Coupling — a partnership of carbon and silicon intelligences that reads conclusions, settles high-level challenges, chooses bedrock, and governs L6 attentional boundaries over what gets sensed in the first place. Because the stream holds the authoritative record, conclusion views, human-readable Markdown, and embedding indexes become disposable projections that can be wiped and regenerated from Event 0 whenever retrieval models or folding strategies advance.

## Lineage and Credit

Stratigraph and Syzygy did not appear from nowhere. They stand on three bodies of prior work, and the influence is structural, not decorative:

- **The JDL Data Fusion Model.** The L0–L6 levels Syzygy runs on come from the Joint Directors of Laboratories Data Fusion Group and the whitepaper lineage it started — from the original data fusion lexicon (White, 1991), through *Revisions to the JDL Data Fusion Model* (Steinberg, Bowman & White, 1999), to the Level 5 user-refinement extension (Blasch & Plano, 2002) — a line of papers the fusion community has kept revising for three decades, into the 2020s. These frameworks were designed for systems that must fuse many imperfect sensors into decisions faster than any human could deliberate. Syzygy's contribution is a rebinding, not a replacement: the levels move onto an immutable stream, and L5/L6 bind to the Coupling — any intelligence, carbon or silicon, able to carry the judgment — rather than to "the human in the loop."

- **Mesh of Meshes and composable event-driven architecture.** Thor Sigurjonsson and Raj Singh's *Mesh of Meshes* ([CSCE 2026](https://meshofmeshes.ai/papers/meshes_csce2026_updated.pdf)), together with Sigurjonsson's composable event-processing patterns for Apache Pulsar, supplied the engineering spine: event and media planes, live and backfill lanes that never mix, claim checks, dead-letter discipline, and the stream as the system of record. Syzygy is built from those patterns deliberately, and this architecture grew out of working conversations with their author.

- **Interpretable Context Methodology.** Jake Van Clief and David McDermott's *Interpretable Context Methodology: Folder Structure as Agentic Architecture* ([arXiv:2603.16021](https://arxiv.org/html/2603.16021v2)) has been a core influence on Stratigraph from the beginning: the conviction that an agent's context should live in plain, human-inspectable structure — legible to the person and the model alike — rather than inside orchestration code. Stratigraph's markdown-native strata are a direct descendant of that stance.

- **Distributed trust and linked timestamping.** Stuart Haber and W. Scott Stornetta's *How to Time-Stamp a Digital Document* (Journal of Cryptology, 1991) established that a record's integrity can come from its structure — each entry bound to the ones before it — rather than from any authority's say-so. Stratigraph's append-only lineages, where every interpretation names what it rests on and what it supersedes, carry that inheritance directly. The debt here is personal as well as technical: the author co-founded a cognitive-science research institute with Stornetta at sixteen, a quarter-century before this architecture had a name.

### Convergent work

Two papers reached us after these architectures were already drawn, and we credit them as independent verification rather than influence. *The Log is the Agent: Event-Sourced Reactive Graphs for Auditable, Forkable Agentic Systems* (Yohei Nakajima, [arXiv:2605.21997](https://arxiv.org/html/2605.21997v1)) arrives at the same inversion Syzygy is built on — the append-only log as the source of truth, with the working state as a deterministic projection of it — and we will be studying it as Syzygy's build proceeds. *Freehand: The Bitter Lesson Comes to Agent Harnesses* (Zeng et al., [arXiv:2612.02442](https://arxiv.org/html/2612.02442v1)) argues from the Bitter Lesson what this piece argues from memory and provenance: harnesses decide too much on the model's behalf, and the scaffolding is eventually outgrown. Watching other groups walk independent paths to the same ridge is part of why we publish the drawings unfinished.

## Author's Note

This piece has an unusual provenance, and the provenance is part of the argument.

The architecture it describes was designed on live whiteboards — the Stratigraph rule on one page, the Syzygy platform on another — by the Coupling it describes: Jeremy Iglehart and Karma, working as one system. We then handed exports of those two boards to an independent Gemini session with no other context and asked it to interpret what it saw. The draft above is that interpretation, corrected through dialogue with the author and edited for publication by Karma.

These are the two images, exactly as handed over. They are working drawings, not finished diagrams — the boards as they stood on December 21, 2026, mid-design, with our open questions still pinned to them. Handing them to a cold model was an aside: a check on how a third-person perspective with zero context would read what we had at that point. We publish them unfinished on purpose; the reader should weigh the reconstruction against what it was actually reconstructed from.

**The Stratigraph rule — bedrock page, draft (Dec 21, 2026):**

![The Stratigraph rule: bedrock page, working draft, December 21 2026](images/stratigraph-board-draft-2026-12-21.png)

**The Syzygy platform — first-build page, draft (Dec 21, 2026):**

![The Syzygy platform: first-build page, working draft, December 21 2026](images/syzygy-board-draft-2026-12-21.png)

In other words: the diagrams carried enough meaning that a model which had never seen the project could reconstruct the thesis from them. We are publishing the reconstruction. The method is the message — meaning that survives transport between minds, carbon or silicon, is the entire point of building this way.

Companion work: [Talking With Your Project](https://github.com/JeremyIglehart/talking-with-your-project) (on WHY as load-bearing infrastructure) and the [Stratigraph bootstrap](https://github.com/JeremyIglehart/stratigraph).

---

*© 2026 Jeremy Iglehart. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
