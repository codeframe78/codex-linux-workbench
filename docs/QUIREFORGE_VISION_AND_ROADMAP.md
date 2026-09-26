# QuireForge — Full Vision and Path Forward

**Prepared by:** Claude (Cowork), for James, to hand to ChatGPT
**Date:** 2026-08-27
**Companion documents (already in `docs/`, full technical detail lives there):**
`PROPOSAL_QUIREFORGE_DIRECTION_RECOMMENDATION.md` (the continuity-layer architecture, the M70 contract as refined by ChatGPT's review, and the capability-parity track) and `PROPOSAL_PERSISTENT_PROJECT_MEMORY_AND_AGENT_CONTINUITY.md` (earliest draft, superseded, kept for provenance). This document is the synthesis of both, plus one decision that's still open — see section 8.

---

## 1. The vision, in one paragraph

QuireForge is not an AI coding IDE and not a GUI for Codex. It's the durable substrate underneath a human–AI engineering relationship — James's real, years-long working relationship with ChatGPT, used as the design input rather than an abstract idea of what an AI coding tool should do. Its job is to hold what a project actually knows (decisions, constraints, evidence, rejected approaches, open questions), keep authority and recommendation visibly distinct, bound agent autonomy to what's actually been authorized, and hand all of that to whichever AI development agent is acting — so James stops being the thing that keeps five different context windows in sync, and any agent, including one that doesn't exist yet, can pick up a project mid-stream and already know what it knows. Providers and models will change. The project's accumulated knowledge, its evidence trail, and James's authority over it are the parts meant to last.

## 2. What it is, and isn't

**Is:** a project's typed, provenance-tagged knowledge; its evidence trail; its authority model (owner-bound vs. agent-bound vs. bounded-autonomous); and agent-neutral context assembly, all held independent of any single conversation, model, or provider. Agents read from it, propose into it, and — only with James's approval — write binding facts into it. It's also, concretely, a real desktop application with genuine capability: project/file attachment, Git review and mutation, managed worktrees, an integrated terminal, and supervised agentic coding through Codex today — all of that already exists and stays.

**Isn't:** a multi-model chat switcher scored by how many tabs or agents it can run at once; a rigid requirements-form tool that kills the conversational back-and-forth that actually produces good specs; an approval-fatigue machine that asks for a click every thirty seconds; or a rebuild of anything currently working. And, as of this week's clarification, it also isn't limited to that continuity layer alone — it needs real capability parity with the AI desktop products it's implicitly competing with, not just a superb memory system bolted onto a narrower feature set. Section 5, track B, exists because of that.

## 3. The relationship it's built to enable

Distilled from James's own description of how he actually works with ChatGPT, not a generic model of AI-assisted coding:

- James owns intent, requirements, judgment, and final authority. The AI provides technical reasoning, translation, continuity, investigation, and planning. Development agents implement. Evidence — especially James's own hands-on trial of something, which outranks an agent's self-report — determines what actually happened.
- Continuity is not the same thing as conversation history. An established decision, a rejected approach, or an accepted constraint has to remain binding project knowledge without James re-teaching it every session, and has to survive an agent being replaced.
- Recommendation and authorization are never the same act. An agent proposes; James decides. Nothing silently reinterprets what he asked for and explains afterward.
- Disagreement is evidence-grounded on both sides — neither James nor the AI gets automatic epistemic authority, and an agent should say "I don't know how this is exposed" rather than falsely declare something impossible.
- "Done" isn't one boolean. Implementation, validation, and James's own acceptance are separate, trackable states.
- Bounded autonomy, not per-command approval: full agent latitude inside an authorized objective, escalation only at an explicitly declared boundary.

## 4. The architecture spine

Six subsystems, each extending something that already exists in QuireForge rather than inventing from nothing (full field-level specification is in the direction-recommendation document):

1. **Typed project knowledge** — nine record kinds (owner-decision, constraint, observed-fact, verified-implementation, agent-claim, assumption, recommendation, rejected-approach, unresolved-question), each carrying provenance, status, evidence links, and a supersession pointer. Extends M66's pattern; lives beside it, not inside it (M66 stays read-only and content-free by contract — verified against its own doc).
2. **Evidence as a participant** — test/build/package results, and James's own trial-and-report, linked to the knowledge records they support or contradict, with a traceable claim → evidence → conclusion chain. No silent status flips.
3. **Objective-scoped bounded autonomy** — every authorized milestone/task declares what an agent can do without asking again and what counts as a boundary crossing. Generalizes AGENTS.md's existing autonomous-supervisor rule from a repo-wide prose policy into a native, per-objective contract for every attached project.
4. **Agent-neutral context assembly** — at the start of any capability-bearing thread, the native layer assembles the relevant slice of project knowledge and hands it to whichever agent is acting, in the same shape regardless of provider. Extends M60's assembly machinery and the M61/62/67 adapter boundary.
5. **Three-part completion model** — implementation / validation / acceptance tracked independently; visual/UX correctness counts as real completion, not a footnote to passing tests.
6. **Recovery over reset** — known-good checkpoints at objective boundaries, change provenance, isolate-and-repair as the default rather than throwing away valid work.

## 5. The two-track roadmap

**Track A — Continuity (M70–M75).** The six subsystems above, built as a milestone arc. M70 (Typed Project Knowledge Foundation) has already been through one review cycle: ChatGPT correctly identified that it must be a new native service beside M66, not an expansion of M66 (verified against M66's actual contract), and specified concrete record fields, a two-state-machine model (binding vs. non-binding), owner-only write/read access for this first slice, and acceptance evidence. That correction is folded into the direction-recommendation document. M71 (evidence linkage), M72 (objective-scoped authority), M73 (agent-neutral context assembly — this is the slice that actually closes the loop, since agent write access to the ledger arrives here, not in M70), M74 (completion model), and M75 (cross-agent handoff proof, dogfooded on QuireForge's own repo) remain as scoped, pending the same kind of review M70 already got.

**Track B — Capability parity (M76+).** QuireForge already matches or exceeds Claude Desktop / ChatGPT Desktop / Codex Desktop on project/file access, Git, worktrees, terminal, and agentic coding. It does not yet match them on real browser use, real external connectors/MCP, or real scheduled/background work — those exist today only as fictional fixtures (M57, M58) or a read-only catalog (M25), with four unimplemented decision records from M68 waiting to become real milestones. Track B turns those into production implementations, narrowest/lowest-risk first: real browser research (production version of M58's already-ratified contract) → connector read access → scheduled work → connector mutation/delivery last, since it's the only one with real external side effects. Every new capability plugs into the same Action Card / authority-gateway mechanism as Track A rather than inventing its own trust model, and AGENTS.md's existing human-only hard stops (credentials, browser sessions, production, destructive actions) apply with full force throughout, especially at the exact points this track needs them most.

**Resolved 2026-08-27 — single interleaved delivery stream, not parallel branches.** ChatGPT's recommendation, adopted: parallel Track A/B branches would both touch the native bridge, project storage, the authority lifecycle, and the package-acceptance path, forcing an integration milestone *after* each branch had already separately paid for full validation — slower and less trustworthy than one clean sequence, and it couldn't avoid Track B's human-only browser/account decision points regardless. One serialized order instead:

1. M70 — Typed Knowledge Foundation
2. M71 — Evidence Linkage
3. M76 — Isolated Read-Only Browser Research
4. M72 — Objective-Scoped Authority Boundaries
5. M77 — Connector Read Access
6. M73 — Agent-Neutral Context Assembly
7. M78 — Scheduled/Background Work
8. M74 — Three-Part Completion Model
9. M79 — Connector Mutation and Delivery
10. M75 — Cross-Agent Handoff Proof and Recovery

Rationale: M70/M71 establish durable records and traceable evidence before the first real external observation (browsing) arrives. M76 lands early — third in line — so capability parity doesn't wait behind the full continuity arc; its first version is isolated and read-only, no ambient sessions, credentials, downloads, form submission, or agent-directed context transfer. M72 precedes connector reads and scheduling because those capabilities need a real per-objective boundary, not just project association. Connector reads (M77) precede scheduling and mutation — lower risk, easier to bound, and they honestly expose the credential/account-reference gaps early. M73 has to land before an acting agent can receive ledger context or create non-binding records — it doesn't get smuggled into the browser or connector work ahead of it. Scheduling (M78) follows objective boundaries because background work is otherwise indistinguishable from standing authority. Mutation/delivery (M79) sits second-to-last because it needs the strongest finality, confirmation, reconciliation, and recovery proof — M74's completion model is already in place to support it by the time it arrives, and M75 closes the sequence as the capstone cross-agent handoff and recovery proof once everything else, including mutation, exists to be proven against.

**Following the core ten, three confirmed-override capability milestones close out the sequence:**

11. M82 — Remote Session Relay (on/off-network mobile access)
12. M81 — Live Provider Connection (image-generation prerequisite)
13. M80 — Approved Computer Use

M82 goes first of the three because it's the most direct extension of what M72/M73 already build — the same authority/approval machinery, reached from a new surface, not a new tier (see section 10). It still comes after the core ten because a relay reachable off James's home network is new network-facing attack surface that deserves the fully-proven authority/evidence/completion model behind it, not the partially-built version. M81 follows as pure provider-adapter plumbing with no direct dependency on M82. M80 stays last, as originally reasoned: it's the highest-risk item on the whole list and should only be built once every other capability has proven the authority/evidence/completion machinery end to end.

## 6. Decisions already locked — do not relitigate

These were explicitly confirmed by James and should be treated as settled requirements when reviewing everything above, not reopened for debate:

- QuireForge's own repo does **not** migrate its ADR/`CURRENT_STATE.md` process onto the new ledger. It stays separate, reopened only by a future ADR on real evidence the ledger has held up elsewhere — the same trigger-based pattern ADR 0028 already uses for Qt.
- Approval friction gates on a record **becoming binding**, never on **creation**. `owner-decision`, `constraint`, and acceptance status always require James's explicit approval. Every other record kind is freely created by an agent already working inside an authorized objective.
- M70 is a new native service beside M66, not an expansion of it; M69C's lifecycle is a pattern to follow, not a service to extend directly (it has no database dependency by design).
- Track B (capability parity) proceeds rather than waiting indefinitely behind Track A.

## 7. Preserve / extend / rethink / don't build

**Preserve:** the authority-boundary discipline already running through M55/59/60/61/62/66/69C and AGENTS.md — the right instinct, now pointed at knowledge continuity as well as execution. The Tauri/Rust/React stack. Every existing no-transmission/no-credential-collection boundary, untouched.

**Extend:** M60's assembly machinery, M52's durable-record pattern, M61/62/67's provider-neutral adapters, AGENTS.md's supervisor rule (repo-wide → per-objective), and M57/M58/M68's dormant decision records into Track B's real implementations.

**Rethink:** the all-or-nothing prose-narrative model of project documentation — but only for the projects QuireForge *manages*, not for QuireForge's own repo. AI-authored prose about an AI's own work, written after the fact, has no structural check against what the owner actually decided; once the ledger exists and is proven, a managed project's equivalent of `CURRENT_STATE.md` should become a generated view over it. QuireForge's own `CURRENT_STATE.md`/ADRs stay authoritative on their current terms — per section 6's locked migration decision, they don't migrate onto the ledger, full stop, not even as a generated view, until a future evidence-triggered ADR says otherwise. *(Corrected 2026-08-27 — the original wording here contradicted the locked migration decision; caught by ChatGPT's review.)* Also rethink the current all-or-nothing "milestone complete" framing generally, replaced everywhere by the three-part completion status.

**Don't build:** a general-purpose multi-model chat framework as a goal in itself; a rigid requirements-form UI; per-command approval as any kind of default; anything duplicating reasoning the underlying model already does well.

## 8. Resolved — sequencing question answered

The parallel-vs-interleaved question this document originally closed on is resolved — see section 5's delivery order and rationale. ChatGPT's answer (interleaved, single stream, not parallel branches) is adopted, along with its correction to section 7's "Rethink" bullet (fixed above, credited there).

**Remaining step:** James's ratification of this order for ADR 0029 and the roadmap. Once ratified, M70 is ready to be specified and implemented as the first slice.

---

## 10. Capability decisions from feature review (2026-08-27)

Following review of the full leading-desktop-app feature menu, four items are decided — three of them overriding Claude's original "recommend against" position, which James was right to push back on where the underlying need was real and the risk was manageable with the right gate.

- **General computer use: adopted, gated by explicit per-invocation operator approval.** Not a blanket capability grant — every computer-use session or task requires its own fresh Action Card approval before the agent gets desktop-control authority, the same pattern M69C already established and M72 formalizes for objectives generally. This operationalizes AGENTS.md's existing hard stop rather than relaxing it: browser/desktop sessions were already listed as human-only; a real, general computer-use capability that requires a fresh approval per invocation *is* that hard stop, made concrete, not an exception to it. Sequenced last in the delivery order — after M75 — since it generalizes and exceeds M76's already-narrow browser contract, and should only be built once the full authority/evidence/completion machinery has been proven end to end on lower-risk capabilities first. New milestone: **M80 — Approved Computer Use**.

- **Image generation: adopted, routed through an already-authorized LLM provider** rather than a bespoke image pipeline — consistent with QuireForge staying provider-neutral rather than bolting on a single-purpose image API. This has a real, currently-unscheduled dependency worth being explicit about: it needs a *live* provider connection, and M61 (Credential Broker) and M62 (Limited Provider Inference Boundary) are decision-only today — no live multi-provider inference exists anywhere in QuireForge yet. Image generation can't actually ship until that gap closes. Turning M61/M62 into a real, narrow, approved provider connection is its own prerequisite milestone, not something to fold silently into image-gen's scope — call it **M81 — Live Provider Connection**, a dependency of image generation rather than a step within it.

- **Configurable personality: adopted.** Low-risk, no architectural coupling to the continuity or capability tracks — a settings-level choice (e.g. terse/pragmatic vs. conversational, echoing Codex's own `/personality` pattern) that can ship any time. Worth treating as an early, cheap win rather than sequencing it deep in the roadmap; it doesn't need to wait on M70 or anything after it.

- **Mobile/remote access to active sessions: adopted, hosting model resolved 2026-08-27.** James's requirement: it has to work on or off the home network — that rules out a pure local-network-only pairing (my original default recommendation) on its own, since that stops working the moment the phone leaves the house. It does *not* require the heavier alternative either: session state and project data stay on James's own machine — nothing migrates to managed cloud infrastructure, no new data-custody story like Claude Cowork's remote-sessions beta. The resolution is a secure outbound relay: the session keeps running locally, and an authenticated, session-scoped, end-to-end channel reaches it through a relay when the phone isn't on the same network as the machine — same custody model as local-only pairing, just reachable from anywhere. New milestone: **M82 — Remote Session Relay**. The same authority/approval machinery applies through this channel as it does locally — mobile access is a new *surface*, not a new *authority tier*; nothing about being remote loosens what an agent can do without James's approval.
  **One real tradeoff worth stating plainly, not glossing over:** this model requires James's own machine to be on and running QuireForge for remote access to work at all — if the machine is off or asleep, mobile access is unavailable, the same way it would be for any local-first tool reached via relay. If James later decides he wants mobile access to work even when his own machine is off, that's a materially different, bigger decision — true cloud-hosted sessions — and should be raised and gated separately rather than assumed here.

---

## Appendix: A worked example

This is drawn from a real Codex session on one of James's other projects — genericized here to keep that project's specifics out of this repo, since the value is the *shape* of the exchange, not its content.

**The exchange, condensed:**

1. James, in plain language, no technical vocabulary: "Still nothing, and you can't see your text anyway — the camera image is covering it."
2. Codex implements several UI changes, then honestly reports a blocked state rather than a false completion: verifying real-camera decoding requires a user-mediated scan on physical hardware, which it can't do itself.
3. James directs *investigative method*, not just the symptom: "can you do a live capture while I scan and diagnose over ADB?"
4. Codex performs live, on-device diagnosis; finds the actual root cause (a concurrency bug silently dropping every camera frame after the first once a lock was acquired); fixes it; and reports concrete live evidence tied to that exact claim — specific frame counts, repeated successful decodes, and an unprompted confirmation that nothing sensitive was logged. Not "tests pass" — hands-on-adjacent proof of the precise thing that was broken.
5. James submits a screenshot with a two-word instruction pointing at what's wrong. Codex catches a remaining pixel-level layout defect no automated test had caught, and fixes it.
6. Two separate "FIXED" declarations appear in this one exchange. Neither was actually final until James's own verification confirmed it.

**What happens to all of this today:** nothing outlives the chat transcript. If Codex — or a different agent — reopens this project in a month, it has no record that this bug happened, why, how it was diagnosed, or that "FIXED" needed correcting twice before it was true.

**What the same exchange would leave behind once M70/M71 exist:**

- A **REJECTED APPROACH** record: "frame-processing throttle silently dropped every frame after the first once its busy lock was acquired" — reason: concurrency-ordering bug; evidence: the live on-device diagnosis session; status: superseded by the corrected implementation. The next agent that touches this code doesn't rediscover this from scratch or re-propose it.
- An **OBSERVED FACT** record: the live verification numbers (frames received/processed, repeated successful decode, confirmation nothing sensitive was logged) — evidence kind: owner-directed live device trial, the highest-weight kind in the hierarchy — linked directly to the corrected implementation it proves.
- An **AGENT CLAIM → superseded → VERIFIED IMPLEMENTATION** chain on the button/camera overlap specifically: Codex's first "FIXED" starts as an agent claim; James's screenshot is the evidence that disproves it, so the record moves to superseded rather than the claim just quietly being wrong; the second, James-confirmed "FIXED" is what actually promotes to verified.
- A separate **acceptance** status, set only once James is satisfied — distinct from both of the above, exactly matching the three-part completion model in section 4.

The point isn't that this specific exchange needs to be stored anywhere. It's that the *pattern* — plain-language correction, honest blocked states, live evidence tied to a specific claim, visual correctness catching what tests didn't, "FIXED" that isn't final until the owner says so — is already how James works, on every project, today. QuireForge's job is to make sure that pattern's output survives past the transcript it happened in.
