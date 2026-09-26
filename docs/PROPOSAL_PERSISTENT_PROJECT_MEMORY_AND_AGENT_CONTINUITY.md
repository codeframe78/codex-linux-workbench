# QuireForge: A Path to Building the Human–AI Engineering Relationship In

**Prepared by:** Claude (Cowork), for James, to hand to ChatGPT/Codex
**Date:** 2026-08-27
**Status:** Proposal for review — not yet an accepted ADR

---

## 0. How to use this document

Everything below is written to be handed directly to ChatGPT and Codex as a
working brief. Section 4 is drafted in QuireForge's own ADR template
(`docs/DECISIONS/000N-*.md`) so it can be dropped in almost as-is once
ChatGPT/Codex have reviewed and adjusted it. Section 5 proposes the
implementation milestone that would follow it, in QuireForge's existing
decision-then-implementation, delivery-slice style. Section 6 is the literal
message to paste to Codex to start.

I am not proposing this as something I built or committed — QuireForge's own
process (AGENTS.md) requires a ratified decision record before implementation,
and ratifying it is James's call, made with ChatGPT/Codex. This document is
the input to that conversation, not a substitute for it.

---

## 1. What you actually described

Stripped to its mechanism, the relationship you described is a five-stage
loop with one non-negotiable rule:

```
intent → reasoning → decision → implementation → evidence
  → evaluation → correction/acceptance → retained knowledge → next objective
```

The rule: **the loop's memory is not the transcript.** A long conversation
history may contain everything that happened, but it does not, by itself,
distinguish an owner decision from a suggestion, a rejected approach from an
unexplored one, a disproven assumption from a live one, or a resolved
question from an open one. Today, ChatGPT approximates that distinction by
being attentive within a conversation and by you re-asserting it when it
drifts. That approximation is real, but it is fragile, it does not survive an
agent swap, and it depends on you doing the remembering when the AI doesn't.

The thing you're asking QuireForge to be is the place where that distinction
becomes structural instead of conversational — where "this is a standing
owner decision," "this was tried and rejected," "this assumption was
disproven by evidence on 2026-08-20," and "this is still open" are typed,
queryable, durable facts, not something that has to be found again in
scrollback or re-explained to whichever agent is doing the work this week.

Three things follow directly from that:

1. **Decisions, constraints, and rejected approaches need to be first-class
   records**, not chat content — written once by the owner (you, sometimes
   with ChatGPT's help translating), read by every agent from then on, and
   changed only by another explicit owner decision.
2. **Evidence needs to be a participant, not an attachment.** A test result,
   a build log, a screenshot, or an agent's report needs to be able to
   *update* a decision's status (open → validated, assumption → disproven)
   rather than just sitting in a chat thread next to the claim it does or
   doesn't support.
3. **The agent underneath has to be swappable without the relationship
   resetting.** Codex today, something else tomorrow — the decisions,
   constraints, and evidence trail have to outlive any single agent's
   context window and any single provider.

None of this replaces ChatGPT's role as the reasoning/translation layer
between your intent and technical implementation. It gives that role
somewhere durable to write down what it concludes, so the next session — with
ChatGPT, with Codex, with whatever comes after Codex — starts from the
project's actual accumulated understanding instead of from zero, or from
whatever fits in the current context window.

---

## 2. What QuireForge already has that this can build on

This is not a green-field ask. Several of QuireForge's existing, *completed*
subsystems are already partial instances of exactly this pattern — the work
ahead is mostly about generalizing and connecting them, not inventing
something new:

- **M60 — Governed Context Assembly** already does deliberate,
  reviewed, minimized selection-and-bundling of project material before it
  reaches an agent — the seed of "assembled context, not ambient context."
- **M66 — Context and Authority Ledger** already exposes a cross-lane,
  content-free record of what was selected, transmitted, and what happened —
  the seed of an evidence/provenance trail, currently scoped to authority
  crossings rather than to decisions themselves.
- **M69C — Action Card Authority Gateway** already has the right shape for
  "an explicit, typed, approvable proposal with a bounded lifecycle and an
  opaque receipt" — the same shape a Decision or a Constraint record needs.
- **M52 — Durable Task Records** already proves out a bounded,
  locally-owned, non-ephemeral record type with organizational status — close
  in spirit to what a Decision or Constraint record needs, just wrong content
  shape (task metadata, not project knowledge).
- **M61/M62/M67 — Credential Broker, Inference Boundary, and Work Adapter
  UX** already establish "the provider/agent underneath is a swappable,
  narrowly-scoped adapter behind a stable native contract" — exactly the
  agent-neutrality principle you're describing, already a load-bearing
  architectural commitment, just not yet extended to *continuity of project
  knowledge* across an agent swap.
- **`docs/DECISIONS/*.md` (ADRs) and `docs/CURRENT_STATE.md`** are, today,
  a human-curated, file-based version of exactly the durable-decision
  record you're describing — for the QuireForge project itself. The
  proposal below is, in effect: *turn what AGENTS.md/ADRs/CURRENT_STATE.md
  already do for the QuireForge project into a native capability every
  QuireForge project gets.*

That last point is worth sitting with: **you have already been running your
desired working relationship on QuireForge itself, by hand, using
Markdown files and discipline.** ADRs are owner decisions. CURRENT_STATE.md
is retained knowledge and evidence. AGENTS.md is a standing constraint every
agent must read before acting. The roadmap's "decision complete" vs.
"implementation complete" split is exactly intent→decision vs.
decision→implementation→evidence. What's missing is that this pattern is
manual, file-based, and specific to QuireForge's own repo — not yet a
capability QuireForge *gives* to any project you point it at, and not yet
something evidence can update automatically.

## 3. What's actually missing

Four gaps, in priority order:

1. **No native Decision/Constraint/Assumption record type.** ADRs exist only
   as hand-written Markdown for QuireForge's own repo. There's no typed,
   native record a user or agent can create for *any* attached project that
   says "this is decided," "this is a hard constraint," "this is an
   assumption we're carrying," with a status and a history.
2. **No link from evidence back to a decision's status.** Test results,
   build output, and agent reports exist (M48 artifacts, M52 tasks, the
   package/validation evidence in CURRENT_STATE.md) but nothing connects
   "this evidence" to "this assumption is now disproven" or "this decision is
   now validated." That linkage is still a human doing it by hand in prose.
3. **No rejected-approach memory.** There's no structural way to record "we
   tried X, it failed because Y, don't propose it again" that an agent is
   required to consult before proposing an approach — today that only lives
   in CURRENT_STATE.md's prose narrative and in your own memory of past
   ChatGPT conversations.
4. **No cross-agent continuity contract.** M61/62/67 make the *runtime*
   agent-neutral, but nothing currently guarantees that Decision/Constraint/
   Evidence records are what gets loaded into a new agent's context at the
   start of a session, replacing "read AGENTS.md and hope the agent
   internalizes it" with "the native layer hands the agent its binding
   context directly."

---

## 4. Draft ADR — for ChatGPT/Codex to review, adjust, and ratify

This follows the existing `docs/DECISIONS/000N-*.md` template exactly (see
ADR 0028 for the pattern) so it can become `docs/DECISIONS/0029-...md` once
accepted.

> ### ADR 0029: Persistent Project Memory and Agent-Neutral Continuity
>
> - **Status:** Proposed
> - **Date:** 2026-08-27
>
> #### Context
>
> QuireForge's product direction (M64–M69) makes a conversation the primary
> interface, with Work and Code as capability states inside a thread. That
> direction currently governs *authority* (what a thread may do) well, through
> M55/M59/M60/M66/M69C, but does not yet govern *knowledge continuity* — what
> a thread, or a later thread, or a different AI development agent, is
> required to know about prior owner decisions, standing constraints, rejected
> approaches, and evidence-backed conclusions before it acts.
>
> Today that continuity exists only informally: in QuireForge's own repo, as
> hand-maintained ADRs and `CURRENT_STATE.md`; in the user's working practice,
> as a long-running ChatGPT conversation the user must keep steering back to
> established ground truth. Neither generalizes to an arbitrary attached
> project, and neither survives an AI development agent being replaced.
>
> #### Decision to make
>
> Introduce a native, project-scoped **Decision & Evidence Ledger**: typed
> records for owner Decisions, Constraints, Assumptions, Rejected Approaches,
> and Open Questions, each with a status, an owner-attributed history, and
> optional links to Evidence records (test results, build/package outcomes,
> agent reports, or explicitly attached artifacts) that can move a record's
> status (e.g., assumption → validated/disproven, question → resolved).
>
> Records are created only through explicit owner action (directly, or via an
> Action-Card-style proposal that the owner approves) or by an agent's
> proposal that requires the same owner approval before it is binding — never
> silently inferred from conversation. At the start of any thread with
> capability (Work or Code), the native layer assembles and surfaces the
> project's live Decision & Evidence Ledger to the acting agent as required
> context, replacing reliance on the agent reading prose documentation or the
> user re-explaining prior ground truth.
>
> #### Constraints
>
> - This is a knowledge/continuity layer, not an authority layer: it does not
>   grant, and must not be conflated with, execution, filesystem, Git,
>   terminal, provider, or credential authority. It reuses M69C's Action Card
>   pattern for *proposing* a Decision/Constraint change, not for executing
>   anything.
> - Ledger records are local and project-scoped by default, following M55/M65
>   custody rules; nothing in this ADR authorizes transmission to a provider.
>   Any future provider-side use of ledger content requires its own capability
>   gate under M61/M62, exactly as M60 bundles do today.
> - The ledger must not become a second, competing source of truth with
>   QuireForge's own `docs/DECISIONS/CURRENT_STATE.md` process for the
>   QuireForge repo itself; this ADR should state whether QuireForge's own
>   project, once this exists, migrates onto it or continues its current
>   hand-maintained process, and why.
> - Evidence linkage must be traceable and falsifiable: a status change from
>   evidence must record what evidence, when, and (if applicable) which agent
>   or run produced it — never a silent status flip.
> - Agent-neutrality is required by construction: nothing in the ledger's
>   schema, storage, or retrieval may name or assume a specific AI provider or
>   development agent. The ledger must be equally usable by Codex, another
>   agent, or a future replacement, through the same M61/M67 adapter boundary.
> - No automatic ledger mutation from raw chat text. A conversational
>   statement becomes a ledger record only through the same explicit,
>   reviewable proposal-and-approval path every other QuireForge authority
>   crossing uses.
>
> #### Required evidence before acceptance
>
> - A concrete record schema (Decision, Constraint, Assumption, Rejected
>   Approach, Open Question, Evidence) with states and allowed transitions.
> - A native contract for how an Evidence record attaches to and can update a
>   Decision/Assumption/Question record's status, with an audit trail.
> - A defined assembly contract: what subset of the ledger a new thread
>   receives as required context, and its size/latency bounds.
> - A migration plan (or explicit non-migration decision) for QuireForge's own
>   `docs/DECISIONS/` and `CURRENT_STATE.md` relative to this system.
> - Confirmation, via the existing M55/M60/M66 boundary tests, that no new
>   transmission, retention, or credential surface is introduced.
>
> #### Decision and consequences
>
> *(left for ChatGPT/Codex and James to complete once the evidence above is
> gathered and the milestone below — or a revised version of it — is
> implemented and validated.)*
>
> #### Reconsideration
>
> Re-open this ADR if evidence shows the ledger duplicates rather than
> replaces QuireForge's own ADR/CURRENT_STATE.md process without benefit, if
> assembly latency or size makes required-context loading impractical, or if
> a materially better continuity mechanism (e.g., reusing an existing M65
> artifact/version primitive instead of a new record type) is identified
> during implementation.

---

## 5. Proposed implementation milestone (after the ADR is ratified)

Following M69's own "delivery order" pattern — smallest safe slice first,
each slice independently validated before the next — the implementation
milestone (call it **M70 — Project Decision & Evidence Ledger**) would
reasonably split as:

1. **M70A — Ledger foundation (record types, no UI).** Native
   Decision/Constraint/Assumption/Rejected-Approach/Open-Question/Evidence
   record types, strict Rust/TypeScript contracts, SQLite schema, owner-only
   write path, no agent-facing read path yet. Mirrors M69C's approach of
   shipping the strict contract before any surface.
2. **M70B — Owner-facing surface.** A reviewable list/detail UI to create,
   read, and change the status of ledger records by hand — the same
   inspectability standard as M52's task records — with no agent involvement
   yet.
3. **M70C — Evidence linkage.** Connects existing evidence sources (M48
   artifacts, package/validation results, task outcomes) to ledger records
   through an explicit, reviewed link — the audited status-change mechanism
   from the ADR.
4. **M70D — Required-context assembly for agent threads.** At Work/Code
   thread start, the native layer assembles the live ledger (or a bounded,
   relevant slice of it) and hands it to the acting agent as required
   context — reusing M60's assembly/minimization machinery rather than
   building a second one. This is the slice that actually closes the loop
   you described: an agent starting fresh now inherits standing decisions
   instead of you re-explaining them.
5. **M70E (stretch, separately gated) — Cross-agent handoff proof.** A
   concrete test: attach a project, establish a Decision/Constraint through
   one agent, swap the underlying adapter (per M61/M67), and prove the new
   agent receives and honors the same standing context without the user
   repeating it. This is the milestone that actually demonstrates
   "the relationship survives the agent."

Each slice should carry the same boundary-preservation section every other
QuireForge milestone does (M48/M55/M60/M63 unaffected, no new transmission,
no new execution authority) and the same evidence bar (validation, E2E,
package gates) before being called complete.

---

## 6. What to literally send Codex to start

> Read `AGENTS.md`, `docs/CURRENT_STATE.md`, and `docs/ROADMAP.md`'s M69
> entry. I'm proposing a new ADR (draft attached/pasted below) and a
> follow-on milestone, M70, for a native Decision & Evidence Ledger — a
> durable, project-scoped record of owner decisions, constraints,
> assumptions, rejected approaches, and evidence-backed status changes, that
> gets assembled and handed to any acting AI development agent (Codex or
> otherwise) at the start of a Work/Code thread, so standing project
> knowledge doesn't have to be re-explained every session or lost when the
> agent changes.
>
> This does not authorize implementation yet. First: review the draft ADR
> for consistency with existing boundaries (M55/M60/M61/M62/M66/M69C), fill
> in the "Required evidence before acceptance" section with real findings
> from the codebase, and propose the record schema and assembly contract
> concretely enough that I can approve or amend it before M70A begins.

---

## 7. One open question for you, James

The ADR above stays silent on one thing that's genuinely your call, not
mine or ChatGPT's to resolve by default: **should QuireForge's own repo
migrate its `docs/DECISIONS/` + `CURRENT_STATE.md` process onto this new
ledger once it exists, or keep both** — the hand-maintained Markdown process
for QuireForge itself, and the native ledger as a capability QuireForge
*offers* to the projects it manages? There's a reasonable argument either
way (dogfooding vs. not destabilizing a process that's clearly working), and
it's exactly the kind of irreversible-ish, product-direction call your own
AGENTS.md reserves for you rather than the agent. Worth deciding before M70D,
not after.
