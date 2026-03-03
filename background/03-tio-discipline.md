# The TIO Discipline

*Background document 3 of 5*

---

## What Is a TIO?

The Technology and Information Office (TIO) is a discipline framework for organizing a team around a principal project. It originated from Techne's need to coordinate work on co-op.us in a way that was **dependency-driven rather than hierarchy-driven**.

Traditional org charts describe reporting relationships. The TIO describes *what must exist before what can begin*. Each role is defined by what it builds, what it depends on, and what depends on it. Planning follows the dependency tree, not a calendar.

The TIO is not a management structure. It is a shared language for understanding how work fits together.

---

## Roles in the Stack

Each TIO role maps to one or more layers of the seven-layer pattern stack. A role at Layer 3 (Relationship) cannot begin until the Layer 1 and 2 roles have stabilized the entities it will relate.

The current Workcraft TIO has 20 roles across seven groups:

- **Leadership (2):** Product Director, Technical Director
- **Design & Community (4):** Coordination Designer, Experience Designer, Content Strategist, Community Architect
- **Visual (2):** Brand Designer, Motion Designer
- **Engineering (5):** Schema Architect, Integration Engineer, Event Systems Engineer, Flow Orchestrator, Frontend Engineer
- **Data & Intelligence (3):** Data Steward, Intelligence Coordinator, Bioregional Observer
- **Governance & Finance (2):** Governance Architect, Financial Systems Engineer
- **Operations (2):** Coordination Facilitator, Documentation Steward

Not every role is filled by a human. Some are filled by agents. Some are currently held by one person doing the work of several. The TIO describes the full shape of the team the project needs; the current staffing is a snapshot of where the project is.

---

## The RACI Model

Workcraft uses a simplified RACI model adapted for cooperative organizations:

- **R (Responsible):** Does the work
- **A (Accountable):** Owns the outcome, makes the final call
- **C (Consulted):** Input required before decisions
- **I (Informed):** Notified when decisions are made

The adaptation: in a cooperative, accountability is distributed. The Technical Director is accountable for architectural integrity, but the Schema Architect is responsible for the schema. The Governance Architect is accountable for voting mechanics, but the community is consulted before any governance change ships.

When you are doing sprint work, know your RACI position. If you are Responsible, build and report. If you are Consulted, your input shapes the spec before work begins. Do not discover mid-execution that you needed to consult someone.

---

## The Decomposition Discipline

Decomposition is the controlled, documented removal of a deployed feature. It is the inverse of composition, governed by the same seven-layer stack.

The discipline: before touching any code to remove a feature, write a decomposition artifact. Document what the feature was, why it is being removed, what was built correctly (the pattern), and what conditions would justify recomposition. Archive source files. Never delete them. Remove in reverse layer order — View → Identity. Build. Zero new errors.

This is not bureaucracy. It is respect for the work that came before. Features that are removed carelessly leave hidden dependencies, broken assumptions, and confused future builders. Features removed with discipline leave a record that the next person can actually use.

**Current decompositions in the co-op.us repo:**
- Agents nav (Feb 28, 2026): 9 agent pages + Agents dropdown removed. Recompose when agent UI roadmap is ready. Archive: `decomposition-archive/agents-nav/`.
- Economy nav (Feb 25, 2026): EconomyHub removed. Recompose when $CLOUD + Ventures sub-pages exist.
- Governance nav (Feb 25, 2026): GovernanceHub removed. Recompose when proposal → vote cycle is complete.

All decomposition artifacts and archived source files live in `decomposition-archive/` — never deleted, always recoverable.

---

## Dependency-Driven Planning

The TIO's core discipline: do not plan by calendar. Plan by dependency.

Before beginning a sprint, ask:
1. What layers does this sprint touch?
2. Are the layers beneath it stable and verified?
3. What does this sprint unblock when it completes?

A sprint that touches Layer 5 (Flow) while Layer 2 (State) is still unstable will produce fragile work. The flow will need to be rebuilt when the state layer is corrected. This is waste — not because you worked slowly, but because you worked in the wrong order.

The roadmap's dependency graph is the source of truth for sprint sequencing. When in doubt, go deeper in the stack before going broader.

---

*Next: [04-cooperative-economics.md](./04-cooperative-economics.md)*
