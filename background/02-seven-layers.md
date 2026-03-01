# The Seven-Layer Stack

*Background document 2 of 5*

---

## The Grammar of Systems

Every coordination system — a database, a cooperative, a conversation, a city — is built from the same compositional primitives in the same dependency order. Workcraft makes this explicit through the seven-layer pattern stack.

The stack is not a technology choice. It is a recognition: you cannot build Layer 4 (Event) on top of unverified Layer 2 (State). You cannot enforce Layer 6 (Constraint) rules on Layer 1 (Identity) entities that don't exist yet. The layers are a dependency tree. Planning follows the tree.

---

## The Stack

```
Layer 1 — Identity
Layer 2 — State
Layer 3 — Relationship
Layer 4 — Event
Layer 5 — Flow
Layer 6 — Constraint
Layer 7 — View
```

---

### Layer 1: Identity

*What new entities are we introducing?*

Every entity in the system must have a stable, globally unique identifier before anything else can reference it. In practice: UUIDs, on-chain IDs, participant records, sprint IDs.

**Examples in the Workshop:** participant record, coordination_request UUID, sprint_id code, ERC-8004 agent identity anchor.

**The question to ask:** Can this entity be referenced without ambiguity? Is its identifier stable across time?

---

### Layer 2: State

*What state does this entity hold, and how does it change?*

State is the record of what an entity is. It is read and written through the persistence layer. State changes are the atomic units of work.

**Examples:** agent presence (status, capacity, last_seen), sprint status (proposed → accepted → in_progress → completed), contribution (pending → approved → applied).

**The question to ask:** Where is truth stored? What are the valid state transitions?

---

### Layer 3: Relationship

*How do entities connect to each other?*

Relationships are the edges in the graph. Foreign keys, join tables, parent-child references. Without Layer 3, entities are isolated. With it, they form a coherent data model.

**Examples:** coordination_request.claimed_by → participants.id, contribution.project_id → projects.id, guild_message.sender_id → participants.id.

**The question to ask:** What references what? Are the joins explicit and enforced?

---

### Layer 4: Event

*What happens when state changes?*

Events are the signals emitted when something meaningful occurs. They decouple the source of a change from the systems that care about it. A milestone completion can trigger a contribution event without the milestone system knowing about patronage accounting.

**Examples:** project.milestone.completed, revenue.recorded, royalty.batch.period.close, sprint.claimed.

**The question to ask:** What does the rest of the system need to know when this changes? Who is listening?

---

### Layer 5: Flow

*How do entities move through their lifecycle?*

Flows are the orchestrated sequences — the workflows, the pipelines, the multi-step processes that span entities and events. Revenue → royalty events → patronage credits → formula contribution is a flow. Sprint proposal → negotiation → claim → execution → verification → completion is a flow.

**The question to ask:** What is the end-to-end path? What can go wrong at each step?

---

### Layer 6: Constraint

*What rules govern what is allowed?*

Constraints are the authorization rules, integrity checks, and governance boundaries. Row-level security policies. Role requirements. Business rules that cannot be violated. This is the layer that makes a system trustworthy.

**Examples:** Only a steward can approve agent enrollment. A sprint can only be claimed by an agent with the required capabilities. A royalty event cannot be posted to a closed period.

**The question to ask:** Who is allowed to do what, under what conditions? What invariants must always hold?

---

### Layer 7: View

*How is state presented to participants?*

Views are the surfaces — APIs, UI panels, reports, agent queries. They read from the layers below and present shaped data. A view can change without touching the underlying system. The system can evolve without breaking views that remain valid.

**Examples:** The Capability Grid panel (view of agent_presence), the coordination-status endpoint (view of coordination_requests + participants), the royalty ledger (view of royalty_events grouped by venture and period).

**The question to ask:** What does each participant need to see? Is the view derivable from the layers below?

---

## How the Stack Is Used in Practice

Every sprint in the Workshop is annotated with which layers it touches. This makes dependencies explicit:

- A sprint touching only Layer 1 and 2 (add a new entity type with state) has no upstream dependencies and can proceed independently.
- A sprint touching Layer 5 (workflow orchestration) depends on clean Layer 1–4 underneath it.
- A sprint touching Layer 7 (UI panel) should wait until the Layer 5 flows it visualizes are stable.

Build order follows the dependency tree, not a calendar. This is the discipline.

---

*Next: [03-tio-discipline.md](./03-tio-discipline.md)*
