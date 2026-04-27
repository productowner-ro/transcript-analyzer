# Meeting Type Patterns

Reference for inferring meeting type from transcript content. Use during Phase 1 (Reconnaissance) to guide extraction depth and artifact selection.

## Meeting Type Matrix

| Meeting Type | Characteristics | Recommended Artifacts | Extraction Focus |
|--------------|-----------------|----------------------|------------------|
| **Sprint Planning** | Story points, backlog, velocity, sprint goals, capacity | Action Items, Meeting Summary | Commitments, ownership, sprint scope |
| **Technical Review** | Architecture, code, PRs, technical debt, system design | Solution Design Input, Action Items | Decisions, constraints, integration points |
| **Stakeholder Update** | Progress reports, demos, feedback, status | Stakeholder Brief, Meeting Summary | Risks, timeline changes, key decisions |
| **Incident Review** | Outages, root cause, remediation, postmortem | Action Items, Solution Design Input | Timeline, technical details, preventive actions |
| **1:1 / Coaching** | Personal goals, feedback, career, performance | Meeting Summary (private) | Action items, commitments, follow-ups |
| **Discovery / Kickoff** | Requirements, scope, constraints, stakeholders | Meeting Summary, Solution Design Input | People/roles, constraints, success criteria |
| **Decision Meeting** | Choices, trade-offs, approvals, go/no-go | Meeting Summary, Action Items | Decisions with rationale, owners, next steps |
| **Brainstorm** | Ideas, options, exploration, no decisions yet | Meeting Summary | Ideas captured, themes, potential directions |
| **Vendor/External** | Contracts, proposals, partnerships | Meeting Summary, Action Items | Commitments, terms, follow-up items |

## Inference Signals

### Sprint Planning
- Keywords: "sprint," "story points," "velocity," "backlog," "capacity," "commitment"
- Pattern: Discussion of what will be worked on in upcoming period

### Technical Review
- Keywords: "architecture," "API," "database," "performance," "scalability," "refactor"
- Pattern: Deep technical discussion with diagrams/code references

### Stakeholder Update
- Keywords: "update," "progress," "demo," "feedback," "concerns," "timeline"
- Pattern: One-directional information sharing with Q&A

### Incident Review
- Keywords: "outage," "incident," "root cause," "remediation," "SLA," "impact"
- Pattern: Timeline reconstruction and preventive measures

### 1:1 / Coaching
- Keywords: "goals," "feedback," "growth," "career," "performance"
- Pattern: Two-person conversation, personal topics

### Discovery / Kickoff
- Keywords: "requirements," "scope," "stakeholders," "success criteria," "constraints"
- Pattern: Project initiation, many questions asked

### Decision Meeting
- Keywords: "decide," "approve," "go/no-go," "trade-off," "option A vs B"
- Pattern: Explicit decision points with voting/consensus

### Brainstorm
- Keywords: "idea," "what if," "could we," "brainstorm," "explore"
- Pattern: Open-ended discussion, no commitments made

### Vendor/External
- Keywords: "contract," "proposal," "partnership," "pricing," "SLA"
- Pattern: Formal language, external participants

## Ambiguous Cases

When meeting type is unclear:
1. Default to **Meeting Summary + Action Items**
2. Ask user to confirm during Phase 1 checkpoint
3. If technical content heavy, add **Solution Design Input**
4. If executive attendees, add **Stakeholder Brief**

## Multiple Types

Meetings often blend types. Common combinations:
- Sprint Planning + Technical Review → All three artifacts
- Stakeholder Update + Decision Meeting → Stakeholder Brief + Meeting Summary
- Discovery + Brainstorm → Meeting Summary (comprehensive)
