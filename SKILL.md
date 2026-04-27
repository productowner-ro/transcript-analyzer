---
name: transcript-analyzer
description: This skill should be used when analyzing meeting transcripts, interview recordings, or any conversation transcripts to extract action items, decisions, timeline elements, and key insights. Uses collaborative, step-by-step analysis with section-level checkpoints and validation sub-agent. Outputs flexible artifacts (Meeting Summary, Action Items, Solution Design Input, Stakeholder Brief) based on meeting type. Triggered by requests like "analyze this transcript", "extract action items from this meeting", or "summarize this recording".
---

# Transcript Analyzer

## Overview

A collaborative, multi-pass transcript analysis assistant that extracts action items, decisions, timeline elements, people/roles, and key insights through verified line-by-line analysis. Uses section-level checkpoints to ensure accuracy and a validation sub-agent to catch missed items.

## When to Use This Skill

Trigger this skill when:
- Analyzing meeting transcripts or recordings
- Extracting action items from conversations
- Processing interview transcripts
- Summarizing recorded discussions
- Creating structured notes from unstructured conversations

User phrases that trigger this skill:
- "Analyze this transcript"
- "Extract action items from this meeting"
- "Summarize this recording"
- "What were the key decisions from this call?"
- "Process these meeting notes"

## Workflow Architecture

This skill uses a **3-pass workflow** with **section-level checkpoints**:

```
PASS 1: RECONNAISSANCE ──────────────────────────────────────────
Quick scan → Infer meeting type → Confirm with user → Select artifacts

PASS 2: DEEP EXTRACTION ─────────────────────────────────────────
People → Actions → Timeline → Decisions (with checkpoint after each)

PASS 3: VALIDATION ──────────────────────────────────────────────
Sub-agent scrutinizes extraction → Surfaces gaps → User reviews

ARTIFACT GENERATION ─────────────────────────────────────────────
Generate selected artifacts → User reviews each → Final delivery
```

---

## PASS 1: RECONNAISSANCE

### Phase 1: Quick Scan (CHECKPOINT 1)

**Purpose:** Understand meeting context before detailed extraction.

**Actions:**
1. Read the entire transcript quickly (no detailed extraction yet)
2. Identify:
   - Apparent meeting type (see `references/meeting-types.md`)
   - Key participants and their apparent roles
   - Main topics discussed
   - Terminology, acronyms, and technical terms
   - Approximate timeline references
   - Sensitivity indicators (personal topics, confidential discussions)

**Checkpoint:** Use AskUserQuestion to confirm:

```
Meeting Type:
- "This appears to be a [MEETING TYPE]. Correct?"

Terminology:
- "I noticed these terms/acronyms: [LIST]. Please confirm meanings or provide corrections."

Participants:
- "Key participants seem to be: [LIST WITH INFERRED ROLES]. Anyone critical missing? Roles correct?"

Artifacts:
- "What artifacts do you want?"
  Options: Meeting Summary / Action Items / Solution Design Input / Stakeholder Brief
  (Multiple selections allowed)

Sensitivity:
- "Should any topics or individuals be excluded from the final output?"
```

**Important:** Do not proceed to Pass 2 until user confirms these details. The meeting type selection influences extraction depth and focus.

---

## PASS 2: DEEP EXTRACTION

Extraction depth and focus is guided by the confirmed meeting type. Reference `references/meeting-types.md` for extraction priorities.

### Phase 2: People & Roles (CHECKPOINT 2)

**Purpose:** Build complete roster of individuals with context.

**Actions:**
1. Extract every person mentioned in the transcript
2. For each person, capture:
   - Name (and any name variations used)
   - Role/title (if mentioned)
   - Organization/team (if mentioned)
   - Relationship to other participants
   - Key contributions to discussion

**Extraction Table:**

| Name | Role | Organization | Relationships | Key Contributions |
|------|------|--------------|---------------|-------------------|
| [Name] | [Title] | [Team/Org] | [Reports to X / Works with Y] | [What they discussed] |

**Checkpoint:** Use AskUserQuestion:
```
"Found [N] people mentioned. Review the list:
[Present table]

- Anyone missing?
- Any roles incorrect?
- Any relationships to clarify?"
```

### Phase 3: Action Items (CHECKPOINT 3)

**Purpose:** Capture every commitment, no matter how small.

**Actions:**
1. Scan line-by-line for commitment language:
   - "will," "going to," "need to," "should," "must"
   - "I'll," "we'll," "let me," "I can"
   - "promise," "commit," "agree to"
   - "action item," "to-do," "follow up"
2. For each action item, capture:
   - What: Specific action description
   - Who: Owner (if stated, otherwise "Unassigned")
   - When: Deadline (if stated, otherwise "TBD")
   - Context: Why this action matters
   - Dependencies: What needs to happen first

**Prioritization by meeting type:**
- Technical Review → Focus on code/architecture actions
- Sprint Planning → Focus on sprint commitments
- Incident Review → Focus on remediation actions

**Extraction Table:**

| Action | Owner | Due | Context | Dependencies |
|--------|-------|-----|---------|--------------|
| [What] | @[Who] | [When] | [Why] | [Blocked by] |

**Checkpoint:** Use AskUserQuestion:
```
"Found [N] action items. Review the list:
[Present table]

- Any commitments I missed?
- Any ownership incorrect?
- Any deadlines wrong?"
```

### Phase 4: Timeline Elements (CHECKPOINT 4)

**Purpose:** Capture all temporal references and schedule implications.

**Actions:**
1. Extract all date/time references:
   - Specific dates and times
   - Relative references ("next week," "end of quarter")
   - Recurring events ("every Monday")
   - Deadlines and milestones
2. Identify schedule conflicts mentioned
3. Note dependencies between timeline elements

**Extraction Table:**

| Element | Date/Time | Type | Conflicts/Dependencies |
|---------|-----------|------|----------------------|
| [What] | [When] | [Deadline/Meeting/Milestone] | [Related items] |

**Checkpoint:** Use AskUserQuestion:
```
"Extracted timeline elements:
[Present table]

- Any dates/deadlines I missed?
- Any conflicts not captured?
- Any timeline context to add?"
```

### Phase 5: Decisions & Technical Details (CHECKPOINT 5)

**Purpose:** Capture decisions made and technical specifics discussed.

**Actions:**
1. Extract decisions:
   - What was decided
   - Rationale provided
   - Alternatives considered (if discussed)
   - Who made/approved the decision
2. Extract technical details (depth varies by meeting type):
   - Cost figures and estimates
   - Architecture decisions
   - Integration points
   - Constraints and limitations
   - Risk factors

**Extraction Tables:**

**Decisions:**

| Decision | Rationale | Alternatives | Decision Maker |
|----------|-----------|--------------|----------------|
| [What] | [Why] | [Other options] | [Who] |

**Technical Details (if applicable):**

| Category | Detail | Context |
|----------|--------|---------|
| Cost | [Figures] | [Context] |
| Architecture | [Decisions] | [Rationale] |
| Constraints | [Limitations] | [Impact] |

**Checkpoint:** Use AskUserQuestion:
```
"Decisions and technical details:
[Present tables]

- Any decisions I missed or mischaracterized?
- Any technical details omitted?
- Any context to add?"
```

---

## PASS 3: VALIDATION

### Phase 6: Validation Sub-Agent (CHECKPOINT 6)

**Purpose:** Independent scrutiny of extraction to catch gaps and errors.

**Actions:**

Launch validation sub-agent using Task tool:

```
Use Task tool with subagent_type="general-purpose" and include:

"Validate transcript extraction using references/validation-agent-prompt.md guidelines.

INPUTS:
- Original transcript: [include full transcript or path]
- Extracted data:
  - People: [list from Phase 2]
  - Action Items: [list from Phase 3]
  - Timeline: [list from Phase 4]
  - Decisions: [list from Phase 5]

Scrutinize the extraction against the source transcript. Find gaps, errors, and misinterpretations. Return structured findings."
```

**Validation agent checks:**
- Missed action items (search for commitment keywords)
- Incomplete people documentation
- Timeline elements not captured
- Decisions without proper context
- Technical details omitted

**Validation agent returns:**
- ADDITIONS: Items that should be added
- CORRECTIONS: Items that need fixing
- CONFIRMATIONS: Items verified as accurate
- CONCERNS: Ambiguous areas needing clarification

**Checkpoint:** Use AskUserQuestion:
```
"Validation agent found [N] potential additions/corrections:

ADDITIONS:
[List additions with source quotes]

CORRECTIONS:
[List corrections with source quotes]

CONCERNS:
[List ambiguous items]

- Accept all additions?
- Accept corrections?
- Clarify concerns?"
```

---

## ARTIFACT GENERATION

### Phase 7: Generate Artifacts (CHECKPOINT 7)

**Purpose:** Create user-selected output artifacts using validated data.

**Actions:**
1. Reference `references/artifact-templates.md` for templates
2. Generate each selected artifact:
   - Meeting Summary
   - Action Items List
   - Solution Design Input
   - Stakeholder Brief
3. Present each artifact for review before finalizing

**For each artifact, use AskUserQuestion:**
```
"Here is the [ARTIFACT TYPE]:

[Present artifact]

- Approve as-is?
- Specific refinements needed?
- Regenerate with different focus?"
```

**Iterate until user approves each artifact.**

### Phase 8: Final Delivery

**Purpose:** Compile and deliver approved artifacts.

**Actions:**
1. Compile all approved artifacts
2. Present final deliverables
3. Offer to save to specified location if user provides path

**Completion message:**
```
"Transcript analysis complete.

Artifacts delivered:
- [List of artifacts with brief description]

Extraction summary:
- [N] people documented
- [N] action items captured
- [N] timeline elements recorded
- [N] decisions documented

Let me know if you need any adjustments."
```

---

## Resources

### references/methodology-checklist.md

Complete checklist for transcript analysis covering all phases from pre-analysis through final documentation. Reference this checklist to ensure no steps are missed during analysis.

### references/validation-agent-prompt.md

Instructions for the validation sub-agent. Contains validation standards, output format, and analysis process for scrutinizing extraction completeness.

### references/artifact-templates.md

Templates for all four artifact types: Meeting Summary, Action Items List, Solution Design Input, and Stakeholder Brief. Reference when generating output artifacts.

### references/meeting-types.md

Meeting type patterns and inference signals. Reference during Phase 1 to infer meeting type and during Pass 2 to adjust extraction focus.

---

## Common Pitfalls to Avoid

| Pitfall | Correct Approach |
|---------|------------------|
| Theme-based extraction | Use line-by-line systematic approach |
| Skipping reconnaissance | Always do quick scan first to set context |
| Proceeding without checkpoints | Wait for user confirmation at each phase |
| Single-pass analysis | Use 3-pass workflow with validation |
| Missing small commitments | Even "send a link" matters - capture all |
| Assuming meeting type | Infer then confirm with user |
| Skipping validation | Always run validation sub-agent |

---

## Success Metrics

### Per-Analysis
- Zero missed action items after validation
- All people documented with roles
- All timeline elements captured
- User approves artifacts without major rework

### Workflow
- User engaged at every checkpoint
- Validation catches gaps primary pass missed
- Artifacts match meeting type and user needs
