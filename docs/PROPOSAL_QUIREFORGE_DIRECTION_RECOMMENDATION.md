# QuireForge Direction Recommendation

**Prepared by:** Claude (Cowork), for James, to hand to ChatGPT/Codex
**Date:** 2026-08-27
**Supersedes:** the narrower M70 sketch in `docs/PROPOSAL_PERSISTENT_PROJECT_MEMORY_AND_AGENT_CONTINUITY.md` (2026-08-27, earlier today) — that document undersized the problem. This one replaces its scope; keep its ADR template and repo-convention notes, not its content.
**Status:** the two open questions this document originally raised (migration, approval friction) are resolved — see section 8. ChatGPT reviewed this document on 2026-08-27 and corrected M70's scope (§6) — verified against `docs/MILESTONE_66_CONTEXT_AUTHORITY_LEDGER.md` and `docs/MILESTONE_69C_ACTION_CARD_AUTHORITY_GATEWAY.md`, both confirmed accurate. That correction is folded in below. Remaining open item: James's ratification of the corrected M70 contract, so Codex can begin implementation.

---

## 0. What changed

Your brief isn't an elaboration of what I already proposed — it's a working specification I didn't have. The earlier proposal treated "durable decisions" as roughly one new record type bolted onto the existing Context Ledger. Your actual working relationship has a real taxonomy (owner decision vs. agent claim vs. recommendation vs. observed fact vs. verified implementation vs. rejected approach), a real authority model (bounded autonomy inside an authorized objective, escalation at boundary crossings), a real evidence hierarchy (your own hands-on trial outranks an agent's self-report), and a real definition of "done" that splits implementation from validation from your acceptance. That's not a bigger version of my draft — it's a different, more specific system, and it's one you've already been running by hand for years. QuireForge's job is to stop making that system live entirely in your head and in ChatGPT's context window.

I'm not going to restate your 50 points back to you. Below is what I recommend building, why, how it maps to what QuireForge already has, and what I think you should deliberately *not* build.

---

## 1. The thesis

**QuireForge is not an AI coding IDE. It's the durable substrate underneath a human–AI engineering relationship, which AI development agents plug into and out of.** Its product is not "chat with your codebase" — it's *the project remembering what it knows, distinguishing who said so, and handing that to whichever agent shows up next, so you stop being the thing that keeps the state consistent.*

Everything below either builds toward that thesis or is scored against it.

---

## 2. What QuireForge fundamentally is, and is not

**Is:** a project's persistent, typed knowledge (decisions, constraints, claims, evidence, rejected approaches, open questions), its authority model (what's yours to decide, what's delegated, what's bounded-autonomous), and its evidence trail — held independent of any conversation, any model, any agent, and any provider. Agents read from it, propose into it, and (only with your approval) write binding facts into it.

**Is not:**
- A GUI for Codex, or for any single provider. (Already a stated non-goal — this generalizes it from "don't hardcode the runtime" to "don't hardcode the *relationship*.")
- A multi-model chat switcher. Running five agents in five tabs doesn't produce the thing you described; shared, typed, evidence-linked project state does. Chat surface is a UI convenience on top of this; it is not the differentiator.
- A rigid form-filling requirements tool. Conversation stays exactly as fluid as it is today — your iterative-refinement pattern (§10 of your brief) is a feature, not a problem to route around. What changes is that once refinement *converges*, that outcome becomes a structured, typed, provenance-tagged record instead of evaporating back into scrollback.
- An approval-fatigue machine. The authority model has to default to bounded autonomy inside an authorized objective, or it becomes the "click approve every thirty seconds" failure you explicitly ruled out.
- A rebuild. Tauri/Rust/React stays; M55/59/60/61/62/66/69C's authority-boundary machinery stays and gets extended, not replaced; the chat-first direction (M64–M69) is the right interface for this and stays.

---

## 3. The architectural spine

Six subsystems. All six already have a partial precedent somewhere in QuireForge's existing milestones — this is deliberate; I'm recommending extension over invention wherever there's a real foundation to extend.

### 3.1 Typed Project Knowledge, with provenance as a first-class field

Not one "Decision" record type — your own taxonomy, which is more precise than what I drafted earlier:

- **OWNER DECISION** — binding until superseded, creatable only by your explicit approval (directly, or via an agent proposal you approve — never silently).
- **CONSTRAINT** — a standing boundary ("Linux-only," "never this deployment path"), same authority rule.
- **OBSERVED FACT** — something demonstrated by evidence (a test passed, a screenshot shows X), not asserted by an agent.
- **VERIFIED IMPLEMENTATION** — implementation status *plus* a linked validation record; distinct from a bare "done" claim.
- **AGENT CLAIM** — what an agent asserts happened. Lower authority than OBSERVED FACT by construction; a claim doesn't become a fact until evidence backs it, and your own hands-on trial is the highest-weight evidence kind, above automated test output, above an agent's self-report of its own work (this directly matches your §7: "if ChatGPT says something was fixed and I can still see the bug, the bug is not fixed").
- **ASSUMPTION** — carried belief, explicitly flagged as unverified, with a status that can flip to validated/disproven when evidence arrives.
- **RECOMMENDATION** — an agent's proposal. Never auto-promotes to OWNER DECISION. This is the field that makes "recommendation vs. authorization" (your §4/§14) structurally visible instead of a matter of prose tone.
- **REJECTED APPROACH** — what was tried, why it failed, what evidence proved it, and a "do not retry unless condition Z changes" gate. This is the single highest-leverage record type in the whole list: it's the direct fix for your most-cited failure mode (§11, §12 — repeating solved problems and failed troubleshooting steps).
- **UNRESOLVED QUESTION** — explicitly open, so "we don't know yet" is a real state distinct from an agent inventing an answer or wrongly declaring impossibility (§15).

Every record carries: authority (who/what asserted it), status, evidence links, and a supersession pointer (your §8 example — Constraint → Authority: Owner decision → Status: Active → Supersedes: prior cross-platform assumption — is exactly the target shape).

**Builds on, corrected 2026-08-27 per ChatGPT's review:** *not* an expansion of M66. M66's contract is deliberately read-only and content-free ("never contains source or artifact bytes, labels, paths, transcripts... provider context," rejects unknown fields) — putting Decision/Constraint content into it would break that guarantee. This is a new, sibling native service; M66 stays untouched as a read-only projection over the *other* governance records, unrelated to this one. M69C's Action Card lifecycle is the right *pattern* for a digest-bound owner-binding flow, but its present implementation can't be reused directly either — it explicitly has no database dependency and accepts no record content. M70 needs its own service patterned after M69C's lifecycle shape, not a literal extension of it.

### 3.2 Evidence as a participant, not an attachment

Evidence records (test run, build output, package/validation gate, screenshot, your own trial-and-report) link to the knowledge records they support or contradict, with a traceable claim → evidence → conclusion chain. Evidence can *change* a record's status (ASSUMPTION → disproven, UNRESOLVED QUESTION → resolved) — but only through an explicit, reviewable act, never a silent auto-flip, matching the same no-silent-mutation rule as everything else in this system.

**Builds on:** M48 (generated artifacts), M52 (task evidence), the existing package/validation/installed-host acceptance gates already narrated in `CURRENT_STATE.md`. Those evidence *sources* already exist; what's missing is the link from a piece of evidence to the specific claim it proves or kills.

### 3.3 Authority and bounded autonomy, scoped to the objective

Every authorized objective (a milestone, a task) carries an explicit boundary declaration: what the agent can do without asking again, and what constitutes crossing into owner-decision territory. Inside the boundary, the agent gets real autonomy — inspect, implement, test, self-correct, no re-approval theater. Outside it (an architectural change, a security-relevant assumption, a scope change), it escalates. This is your §29/§30/§16 all at once: meaningful approval instead of constant approval, and no more of the "AI behaves as though it doesn't know what I've already authorized" pattern.

**Builds on:** AGENTS.md's "autonomous local supervisor" rule almost exactly — that rule already draws this line for *QuireForge's own repo* (routine reversible work proceeds; credentials, production, destructive/irreversible calls stop). The extension is turning that from a rule written in prose for one repo into a native, per-objective, per-project contract every attached project gets, with the same hard stops (credentials, browser/account access, production, destructive actions, irreversible product-direction calls) as defaults.

**The approval line (decided 2026-08-27):** gate on a record *becoming binding*, never on a record being *created*. Recording information is always free; making something authoritative always requires James.

- **Always requires James's explicit approval, no exceptions:** OWNER DECISION, CONSTRAINT, and the *acceptance* leg of the completion status (§3.5). These carry his authority by definition — if an agent could create or flip any of these unilaterally, everything downstream that treats them as settled becomes untrustworthy. This is where friction is never traded for convenience, even at the cost of more clicks.
- **Never gated — freely created by any agent already working inside an authorized objective:** RECOMMENDATION, ASSUMPTION, AGENT CLAIM, UNRESOLVED QUESTION, REJECTED APPROACH, plus OBSERVED FACT and routine VERIFIED IMPLEMENTATION status whenever they're a direct, mechanical readout of evidence (a test passed, a build failed) rather than an assertion of authority. None of these bind anything by existing — a RECOMMENDATION is an invitation to decide, an ASSUMPTION is explicitly flagged unverified, a REJECTED APPROACH is evidence-backed history. Gating their creation would recreate the approval fatigue this design explicitly rules out, for no safety benefit.
- **The one interesting case** — evidence that would, if accepted, cross an objective's declared boundary (a test result implies the approved architecture is wrong, not just that a bug needs fixing) — isn't a new gate. It's the same boundary-crossing escalation above doing its job. The full rule collapses to one sentence: creating and proposing is always cheap; anything that would make something binding — a new OWNER DECISION, a CONSTRAINT change, an acceptance mark, or a boundary crossing — always routes through James, regardless of how routine the surrounding work is.

### 3.4 Agent-neutral context assembly and handoff

At the start of any capability-bearing thread (Work or Code), the native layer assembles the relevant slice of project knowledge — current objective, live constraints, standing decisions, relevant rejected approaches, open questions, recent evidence — and hands it to whichever agent is acting, in the same shape regardless of provider. This is the literal mechanism behind your §23 "Claude enters a project and immediately understands..." scenario, and it's what makes the user stop being "the synchronization bus between AI systems" (§23's exact phrase, and it's the right one).

**Builds on:** M60's Governed Context Assembly (already does deliberate, minimized, reviewed selection-and-bundling — generalize its inputs from "sources" to "the full knowledge taxonomy above") and M61/62/67's provider-neutral adapter boundary (already the right abstraction for "the agent underneath is swappable" — extend it to guarantee identical context assembly regardless of which adapter is active).

### 3.5 A three-part completion model

Every unit of work carries three independent statuses: **implementation** (code changed), **validation** (tests/builds/gates passed), **acceptance** (you tried it and it does what you wanted). "Done" is not a single boolean anywhere in the system, addressing §32 and §33 (visual/UX correctness counting as real completion, not a side note to passing tests) directly.

**Builds on:** the existing package/validation/installed-host gate sequence already in `CURRENT_STATE.md` (implementation and validation are already tracked, if informally) — the missing piece is a distinct, explicit *acceptance* status that only your hands-on confirmation can set, and that's currently conflated with "milestone complete" in the prose narrative.

### 3.6 Recovery over reset

Known-good states at objective boundaries, change provenance (what changed, when, by which agent, against which objective), and a default recovery mode of isolate-and-repair rather than rewind-and-redo (§34/§35). This is a smaller, more mechanical piece than the other five, but it's the one most directly reachable from what already exists — Git history, worktree isolation (M11), and milestone boundaries already provide most of the raw material; what's missing is treating a milestone boundary as a named, referenceable known-good checkpoint the recovery flow can target.

---

## 4. Answering your specific questions directly

- **Core vs. UI convenience:** the six subsystems above are the core. Multi-agent tab count, terminal pane count, prompt-template libraries, model-picker polish are conveniences — legitimate, eventually worth doing, and explicitly *not* where roadmap priority should go before the spine exists. Building those first would produce something that looks like progress and isn't.
- **How project knowledge should be represented:** typed records with provenance and status, as above — not a document store, not embeddings-over-transcripts. `CURRENT_STATE.md`-style prose becomes a *generated view* over the structured store, not the store itself.
- **Conversation vs. durable state:** conversation stays fluid; promotion to durable state is a visible, explicit act (reuse the Action Card gesture), never automatic.
- **Multi-agent context sharing:** shared project state is the synchronization mechanism, not agent-to-agent message passing. When agents disagree (§26), that's a comparison of RECOMMENDATION/AGENT CLAIM records against evidence, surfaced to you, with your resulting call written back as an OWNER DECISION.
- **Human authority representation:** a typed, mandatory field on every record — never inferred from an agent's prose tone.
- **Bounding autonomy:** per-objective, as in §3.3 — this is the one piece of the recommendation I'd call non-negotiable, because it's the one that resolves both of your opposite complaints (over-approval-seeking and over-permissiveness) with a single mechanism.
- **Evidence/validation:** hierarchy above (your trial > automated test > agent self-report), claim→evidence→conclusion traceability, visual/UX evidence treated as legitimate.
- **Failures as durable knowledge:** REJECTED APPROACH as a first-class type an agent must check before proposing — this is the direct fix for your worst-rated failure mode.
- **Agent handoff:** one standard assembled context bundle, same shape for every adapter.
- **Claims vs. facts vs. decisions:** enforced by schema, not convention — an agent literally cannot write an OWNER DECISION record; only your approval path can.
- **Environment/tool capability representation:** a capability registry so "unknown" is a real, representable state before an agent is allowed to declare something impossible (§15).
- **Recovery:** known-good checkpoints at objective boundaries plus change provenance, defaulting to isolate-and-repair.

---

## 5. Preserve / extend / rethink / don't build

**Preserve as-is:** the authority-boundary discipline running through M55/59/60/61/62/66/69C and AGENTS.md — it's the right instinct, already load-bearing, and this whole recommendation is really "point that same discipline at knowledge continuity, not only execution." Preserve the chat-first direction (M64–M69) as the interface. Preserve the Tauri/Rust/React stack and every existing no-transmission/no-credential-collection boundary untouched.

**Extend:** M66 (authority-crossing log → full knowledge taxonomy), M60 (source-bundle assembly → full project-state assembly), M52 (task records → decision/constraint records), M61/62/67 (agent-neutral runtime → agent-neutral context guarantee), AGENTS.md's supervisor rule (repo-wide prose rule → per-objective native contract for every attached project).

**Rethink:** the all-or-nothing prose-narrative model of documentation — for projects QuireForge *manages*, not for QuireForge's own repo. AI-authored prose describing an AI's own work, written after the fact, has no structural check against what you actually decided; once the ledger is proven, a managed project's equivalent of `CURRENT_STATE.md` should become a generated view over it. QuireForge's own `CURRENT_STATE.md`/ADRs are excluded from this — they stay authoritative on their current terms per the migration decision below, not even as a generated view, until a future evidence-triggered ADR says otherwise. *(Corrected 2026-08-27 — this bullet originally implied QuireForge's own docs would become a generated view too, contradicting the migration decision immediately below it; caught by ChatGPT's review.)* Also rethink the current all-or-nothing "milestone complete" framing — replace with the three-part implementation/validation/acceptance status everywhere it's used.

**Migration decision (decided 2026-08-27):** QuireForge's own repo does *not* migrate its `docs/DECISIONS/` + `CURRENT_STATE.md` process onto the new ledger when it ships. That process has real mileage — 70-odd milestones, including honest failed-acceptance entries that prove it isn't just rubber-stamping success — and the ledger will have none. Cutting the project's only working record over to an unproven system risks corrupting the ground truth with the very tool meant to strengthen it. Treat "does QuireForge's own repo eventually migrate" as its own future ADR, reopened only on real evidence the ledger has held up elsewhere — the same trigger-based reconsideration pattern ADR 0028 already uses for Qt. Do use QuireForge's own repo as the *test subject* for M75's cross-agent handoff proof specifically (create a real record, swap the adapter, confirm a new agent inherits it) — dogfood the mechanism without cutting over the authority.

**Don't build:** a general-purpose multi-model chat framework as a goal in itself; a rigid requirements-form UI that would kill conversational refinement; anything that requires per-command approval as the default; anything that duplicates deterministic reasoning the underlying model already does well (your §43 — QuireForge supplies state, memory, tools, authority, evidence, provenance; the model supplies reasoning).

---

## 6. Proposed roadmap arc (replaces the single M70 sketch)

This is bigger than one milestone. Structured as an arc, smallest-safe-slice-first, matching QuireForge's own delivery-order convention. **Resolved delivery order, 2026-08-27:** these five milestones do not run as a standalone arc before or alongside section 9's capability-parity track — they interleave into one ten-item serialized stream: M70, M71, M76, M72, M77, M73, M78, M74, M79, M75. Full rationale in section 9.

1. **M70 — Typed Project Knowledge Foundation.** *Contract refined by ChatGPT's review, 2026-08-27 — this supersedes the looser M70 description from the previous draft.* A new native Knowledge Ledger service, sibling to M66, not an expansion of it. Record kinds: `owner-decision`, `constraint`, `observed-fact`, `verified-implementation`, `agent-claim`, `assumption`, `recommendation`, `rejected-approach`, `unresolved-question`. Required fields: opaque UUIDv7 ID, schema version, project ID, optional task/objective reference, kind, bounded title/body, provenance role (`owner`/`agent`/`system`), status, timestamps, supersedes ID, immutable event history. Storage: a new forward-only SQLite migration and private native-owned tables — no transcripts, raw logs, artifact bytes, credentials, provider/session identifiers, paths, or execution authority. Two state machines, not one: non-binding kinds run `recorded → active → validated|disproven|resolved → superseded|retired`; `owner-decision`/`constraint` run `proposed → pending-owner-binding → active → superseded|retired`. No record is edited in place — a material change creates a successor linked by `supersedes`, preserving history exactly like the rest of QuireForge's immutable-evidence convention. M70's write path is owner-only (native + owner-confirmation only); agent creation — even of the non-binding kinds the approval-line rule already allows — is deliberately deferred to M73, because no acting-agent capability or objective boundary exists yet to scope it. **This is a sequencing decision, not a reopening of the locked-in approval-friction rule**: once agents can write at all (M73), the same bind-vs-create line applies exactly as decided. M70's read path is owner/native inspection only — no agent-facing projection or context assembly (that's M73). Acceptance evidence: strict schema rejection of unknown fields/prohibited content; migration/restart/corruption tests proving atomic history, immutable provenance, valid supersession, and no partial binding; tests proving only the owner-confirmation path can activate a decision or constraint; tests proving no M66 expansion, provider transmission, context assembly, execution, or credential surface; full validation/E2E/package gate before M70 is marked *validated* — not *accepted*, per the three-part completion model in §3.5.
2. **M71 — Evidence Linkage.** Connects existing evidence sources (M48, M52, package/validation gates, and a new explicit "owner trial" evidence kind) to knowledge records via the reviewed claim→evidence→conclusion mechanism (§3.2).
3. **M72 — Objective-Scoped Authority Boundaries.** Generalizes AGENTS.md's supervisor rule into a native, per-objective bounded-autonomy contract (§3.3), reusing the M69C Action Card mechanism for boundary-crossing escalation.
4. **M73 — Agent-Neutral Context Assembly.** Required-context bundle at Work/Code thread start (§3.4), built on M60's assembly machinery and the M61/67 adapter boundary. This is the slice that actually closes your loop — an agent starting fresh inherits standing knowledge instead of you re-explaining it.
5. **M74 — Completion Model.** Three-part implementation/validation/acceptance status (§3.5) applied to the task/milestone system.
6. **M75 (stretch, separately gated) — Cross-Agent Handoff Proof + Recovery.** The concrete test: establish a decision through one agent, swap adapters, prove the new agent inherits it unprompted (§3.4's real payoff); plus known-good checkpointing and isolate-and-repair recovery (§3.6).

Each slice keeps the existing boundary-preservation section (no new transmission, no new execution authority beyond what's declared) and the existing evidence bar (validation, E2E, package gates) before being called complete — and under the new model, "complete" itself gets the three-part status from M74 as soon as that slice exists.

---

## 7. What to send Codex/ChatGPT

> This replaces the ADR 0029 sketch from earlier today — that draft undersized the problem. I want a native, project-scoped, typed knowledge system: OWNER DECISION, CONSTRAINT, OBSERVED FACT, VERIFIED IMPLEMENTATION, AGENT CLAIM, ASSUMPTION, RECOMMENDATION, REJECTED APPROACH, UNRESOLVED QUESTION — each with provenance, status, evidence links, and supersession — assembled as required context for any acting AI development agent at the start of a Work/Code thread, with a per-objective bounded-autonomy contract governing what that agent can do without re-approval, and a three-part implementation/validation/acceptance completion status replacing the current single "done" claim.
>
> Review this against existing boundaries (M55/59/60/61/62/66/69C, AGENTS.md's supervisor rule), and propose the concrete record schema and state machine, how it extends vs. replaces M66's Context Ledger, and a first slice no larger than M70 as scoped in section 6 (record types + storage + owner-only write path, no agent read yet). Two decisions are already made and should be treated as settled requirements, not open design questions: (1) `CURRENT_STATE.md`/ADRs become a generated view over the ledger going forward — QuireForge's own repo does not migrate its authoritative process onto the new system yet (see section 6's migration decision); and (2) the approval line is "gate on binding, not on creation" as specified in section 3.3 — OWNER DECISION, CONSTRAINT, and acceptance status always require James's explicit approval, every other record type is freely created by an agent already working inside an authorized objective. Push back on sequencing or scope before implementation starts, not on these two.

---

## 8. Decisions locked in (2026-08-27)

Both questions this document originally left open are now resolved, per James's confirmation:

- **Migration:** QuireForge's own repo stays on its current hand-maintained ADR/CURRENT_STATE.md process; it does not cut over to the new ledger. Reopen only as a future ADR, triggered by real evidence the ledger has held up elsewhere (same pattern as ADR 0028's Qt reconsideration trigger) — not by default once M70–M75 ship. M75's cross-agent handoff proof still uses this repo as its test subject, dogfooding the mechanism without touching the authority.
- **Approval friction:** gate on a record becoming binding, never on its creation. OWNER DECISION, CONSTRAINT, and acceptance status always require explicit owner approval, with no exceptions. Every other record type (RECOMMENDATION, ASSUMPTION, AGENT CLAIM, UNRESOLVED QUESTION, REJECTED APPROACH, evidence-derived OBSERVED FACT/VERIFIED IMPLEMENTATION) is freely created by any agent already working inside an authorized objective — recording information is always cheap; only making it authoritative costs an approval. Full detail in section 3.3.

Both are now firm enough to hand to Codex/ChatGPT as requirements rather than questions.

---

## 9. Capability-parity track (decided 2026-08-27)

James raised a direct question: does QuireForge actually match what leading AI desktop applications (Claude Desktop, ChatGPT Desktop, Codex Desktop) already do? Honest answer: partially. QuireForge already matches or exceeds them on project/file access (M6), Git review and mutation (M10/M13), managed worktrees (M11), an integrated terminal (M17), and supervised agentic coding through Codex — that's the core of the product and it's deeper than a generic desktop app's file access. It does not yet match them on real browser automation, a real external-connector/MCP ecosystem, scheduled or background/autonomous work, or credentialed third-party integrations. Those exist today only as decision records or fixtures: M58 is a *fictional, local-only, read-only* browser verification contract, not a real browser; M57 is a *fictional* connector fixture; M25's scheduled-task catalog is *read-only* — it displays a schedule, it can't run one; M68 wrote four decision records (browser research, connector read, connector mutation/delivery, scheduled work) but none has been implemented.

The M70–M75 continuity arc (sections 3, 6) does not close this gap and was never going to — it's entirely about memory and knowledge continuity, orthogonal to capability breadth. Nothing in it blocks capability work either. The governance model it's built on (Action Cards, bounded objectives, the Decision Ledger) is precisely the mechanism that lets new capabilities plug in safely and consistently once approved, rather than each needing its trust model invented from scratch.

**Decision:** run a second track in parallel with the continuity arc — implement real (not fixture-only) versions of browser research, connector read access, and scheduled work, building on the existing M57/M58/M68 decision records rather than reopening the decision process. Recommended sequencing, narrowest/lowest-risk first:

1. **Real browser research** — a production implementation of M58's already-ratified "narrow, project/task-scoped, fictional/local-only, read-only verification" contract, made real instead of fictional. Read-only by the existing contract; lowest risk in the track.
2. **Connector read access** — real implementation of M68's connector-read decision record, starting with one or two connectors, read-only.
3. **Scheduled/recurring work** — extends M25's existing read-only catalog to actually fire scheduled work, per M68's scheduled-work decision record.
4. **Connector mutation and delivery** — last in the track, since it's the only item with real external side effects; per M68's connector-mutation decision record.

**Ties to the continuity track:** every new capability's Action Card class registers into the same authority gateway as everything else (M69C's pattern, M72's objective-scoped bounded-autonomy contract) rather than inventing a separate trust model per capability.

**Not renegotiable:** AGENTS.md's existing hard stops — credentials/account access, browser sessions, production, destructive actions, irreversible product-direction calls remain human-only — apply with full force inside this track, especially at the exact moments it needs them most: acquiring a connector credential, opening a browser session with real account access, or approving a connector mutation with real external effect. The autonomous-supervisor rule does not cover these regardless of how routine the surrounding implementation work is.

**Resolved 2026-08-27:** ChatGPT recommended against running this as a literally parallel track — parallel branches would both touch the native bridge, project storage, the authority lifecycle, and the package-acceptance path, forcing a slower, less trustworthy integration milestone after each branch separately paid for full validation, without avoiding Track B's human-only decision points either way. Adopted instead: one interleaved, serialized delivery order combining this track with section 6's continuity arc — see section 6 for the full ten-item order and rationale (M70, M71, M76, M72, M77, M73, M78, M74, M79, M75).

---

## 10. Capability decisions from feature review (2026-08-27)

Separately from the M76–M79 capability-parity track above, James reviewed a full menu of features from leading AI desktop products (Claude Desktop/Cowork, ChatGPT Desktop, Codex) against QuireForge's roadmap. Three of my four original "recommend against" positions were overridden — correctly, where the underlying need was real and a proper gate made the risk manageable. All four are now decided and sequence onto the end of section 6's ten-item order as items 11–13:

- **General computer use — adopted, gated by explicit per-invocation operator approval.** Every computer-use session or task requires its own fresh Action Card approval before the agent gets desktop-control authority — the same pattern M69C already established and M72 formalizes for objectives generally. This operationalizes AGENTS.md's existing human-only hard stop rather than relaxing it: a real, general computer-use capability that requires a fresh approval per invocation *is* that hard stop, made concrete. New milestone: **M80 — Approved Computer Use**, sequenced last — after M75, M82, and M81 — since it generalizes and exceeds M76's already-narrow browser contract and should only be built once the full authority/evidence/completion machinery is proven end to end on lower-risk capabilities first.

- **Image generation — adopted, routed through an already-authorized LLM provider**, not a bespoke image pipeline — consistent with staying provider-neutral rather than bolting on a single-purpose image API. Real dependency: it needs a *live* provider connection, and M61 (Credential Broker) / M62 (Limited Provider Inference Boundary) are decision-only today — no live multi-provider inference exists anywhere in QuireForge yet. New milestone: **M81 — Live Provider Connection**, a prerequisite for image generation rather than a step within its own scope.

- **Configurable personality — adopted.** Low-risk, no architectural coupling to the continuity or capability tracks — a settings-level choice (e.g., terse/pragmatic vs. conversational, echoing Codex's own `/personality` pattern) that can ship any time, independent of this sequence.

- **Mobile/remote access to active sessions — adopted, hosting model resolved.** James's requirement is that it work on or off his home network, which a pure local-network-only pairing can't satisfy on its own. Resolution: session state and project data stay on James's own machine — no migration to managed cloud infrastructure, no new data-custody story — reached through a secure, authenticated, session-scoped relay when the phone isn't on the same network as the machine. Same authority/approval machinery applies remotely as locally; this is a new *surface*, not a new *authority tier*. New milestone: **M82 — Remote Session Relay**, sequenced right after the core ten (before M81 and M80) — it's the most direct extension of M72/M73's existing authority machinery, but the added network-facing attack surface still warrants landing after the core sequence is proven, not inside it. Real tradeoff to keep visible: this model needs James's own machine on and running for remote access to work; true cloud-hosted sessions remain a separate, materially bigger decision if that ever needs revisiting.

Revised full delivery order: **M70, M71, M76, M72, M77, M73, M78, M74, M79, M75, M82, M81, M80.**
