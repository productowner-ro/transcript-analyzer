# Artifact Templates

Templates for transcript analysis output artifacts. Select based on meeting type and user preference.

---

## Meeting Summary

Best for: General meetings, standups, status updates, discovery sessions

```markdown
# Meeting Summary: [Title]

**Date:** [Date] | **Duration:** [Duration] | **Attendees:** [List]

## Key Takeaways
- [Bullet points of main outcomes - 3-5 items max]

## Decisions Made

| Decision | Rationale | Owner |
|----------|-----------|-------|
| [What was decided] | [Why] | [Who owns it] |

## Next Steps
- [Action] - @[Owner] - Due: [Date]

## Open Questions
- [Unresolved items requiring follow-up]

## Notes
[Any additional context worth preserving]
```

---

## Action Items List

Best for: Sprint planning, project kickoffs, task-heavy meetings

```markdown
# Action Items: [Meeting Title]

**Extracted:** [Date] | **Meeting Date:** [Date]

## Immediate (This Week)

- [ ] [Action description] - @[Owner] - Due: [Date]
- [ ] [Action description] - @[Owner] - Due: [Date]

## Short-term (This Month)

- [ ] [Action description] - @[Owner] - Due: [Date]
- [ ] [Action description] - @[Owner] - Due: [Date]

## Long-term / Backlog

- [ ] [Action description] - @[Owner] - Due: [Date/TBD]

## Dependencies & Blockers

| Action | Blocked By | Status |
|--------|------------|--------|
| [Action needing something first] | [What's blocking] | [Waiting/In Progress] |

## Ownership Summary

| Owner | Action Count |
|-------|--------------|
| @[Name] | [N] items |
```

---

## Solution Design Input

Best for: Technical reviews, architecture discussions, incident retrospectives

```markdown
# Technical Decisions: [Meeting Title]

**For:** Solution Design Document
**Date:** [Date] | **Participants:** [Technical leads present]

## Architecture Decisions

| Decision | Context | Alternatives Considered | Rationale |
|----------|---------|------------------------|-----------|
| [What was decided] | [Problem being solved] | [Other options discussed] | [Why this choice] |

## Technical Constraints

- [Constraint 1 - e.g., "Must support 10k concurrent users"]
- [Constraint 2 - e.g., "Cannot modify legacy API"]
- [Constraint 3]

## Integration Points

| System/API | Integration Type | Notes |
|------------|-----------------|-------|
| [System name] | [Read/Write/Both] | [Key details] |

## Technical Debt Identified

- [Debt item 1 - what and why it matters]
- [Debt item 2]

## Open Technical Questions

- [ ] [Question requiring investigation]
- [ ] [Question needing stakeholder input]

## Risk Factors

| Risk | Impact | Mitigation |
|------|--------|------------|
| [What could go wrong] | [High/Medium/Low] | [How to address] |
```

---

## Stakeholder Brief

Best for: Executive updates, cross-team syncs, external stakeholder meetings

```markdown
# Executive Brief: [Meeting Title]

**Date:** [Date] | **Prepared for:** [Audience]

## Bottom Line

[1-2 sentence summary of outcome - what happened and what it means]

## Key Decisions

- [Decision 1 - high-level only]
- [Decision 2]

## Risks & Concerns

| Risk | Impact | Status |
|------|--------|--------|
| [Risk summary] | [Business impact] | [Being addressed / Needs attention] |

## Timeline Impact

- [Any schedule changes or milestone updates]
- [New deadlines introduced]

## Resource Implications

- [Budget, headcount, or other resource changes discussed]

## Next Review

[When stakeholders will receive next update]
```

---

## Usage Notes

1. **Select artifacts during Phase 1** (Reconnaissance) based on meeting type
2. **Combine artifacts** when appropriate (e.g., Meeting Summary + Action Items)
3. **Adapt templates** to specific meeting needs - these are starting points
4. **Preserve source quotes** for critical decisions when context matters
