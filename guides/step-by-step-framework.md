# Step-by-Step Guide: Generic Framework

> **Time**: 2-4 hours | **Difficulty**: Intermediate

---

## Overview

Create a reusable methodology that improves how you solve a category of problems.

**Example**: Bug analysis framework, verification protocol, code style guide

---

## Step 1: Identify the Pattern (15 min)

### Ask Yourself

**Is this a recurring problem type?**
- [ ] Seen this problem ≥3 times
- [ ] Pattern is recognizable
- [ ] Standard approach often fails or is inconsistent

**Can I define clear principles?**
- [ ] Rules can be stated explicitly
- [ ] Principles are falsifiable (can check if followed)
- [ ] Following principles improves outcomes

**Is it reusable across contexts?**
- [ ] Not tied to specific project
- [ ] Applicable to multiple problem instances
- [ ] Others could use this methodology

### Document the Need

```markdown
# Framework Need: [NAME]

## Problem Statement
[What problem does this solve? 2-3 sentences]

## Current Approach Failures
1. [What fails with current approach]
2. [What's inconsistent]
3. [What's missed]

## Proposed Framework Benefits
1. [How framework improves outcome]
2. [What framework guarantees]
3. [What framework prevents]
```

---

## Step 2: Define Core Principles (30 min)

### Brainstorm Rules (10 min)

Write down 5-10 candidate principles:

```markdown
## Candidate Principles

1. [Principle idea 1]
   - What: [What it means]
   - Why: [Why it helps]

2. [Principle idea 2]
   ...
```

### Refine to 3-5 Core (15 min)

For each principle, validate:

- [ ] **Independent**: Not redundant with others
- [ ] **Falsifiable**: Can check if followed
- [ ] **Actionable**: Clear how to apply
- [ ] **Impactful**: Prevents specific failure mode

### Document Principles (5 min)

```markdown
## Core Principles

### Principle 1: [NAME]
**Definition**: [One sentence - what this means]

**Rationale**: [Why this principle exists - what it prevents]

**Application**: [How to apply this in practice]

**Example**:
- ✅ Following: [Concrete example doing this right]
- ❌ Violating: [Concrete example doing this wrong]

### Principle 2: [NAME]
[Same structure]

### Principle 3: [NAME]
[Same structure]
```

---

## Step 3: Standardize Output Format (20 min)

### Design Template Structure

```markdown
## Output Template: [FRAMEWORK-NAME]

### Section 1: [NAME]
**Purpose**: [What this section accomplishes]
**Content**: [What information goes here]
**Format**: [Markdown structure, code blocks, lists]
**Required**: Yes/No

### Section 2: [NAME]
**Purpose**: [What this section accomplishes]
**Content**: [What goes here]
**Format**: [Structure]
**Required**: Yes/No

### Section 3: [NAME]
[...]

### Section N: [NAME]
[...]
```

### Validate Template

- [ ] All principles checkable from output
- [ ] Template forces completeness
- [ ] No ambiguous sections
- [ ] Easy to verify if followed

---

## Step 4: Map Execution Workflow (30 min)

### Identify Phases

Break methodology into sequential phases:

```markdown
## Workflow Phases

### Phase 1: [NAME]
**Goal**: [What this phase accomplishes]
**Trigger**: [What starts this phase]
**Inputs**: [What's needed to start]

### Phase 2: [NAME]
**Goal**: [What this phase accomplishes]
**Prerequisites**: [Phase 1 completed + what else]
**Inputs**: [Output from Phase 1]

### Phase 3: [NAME]
[...]
```

### Document Each Phase

For each phase:

```markdown
### Phase X: [NAME]

**Process**:
1. [Concrete step 1]
2. [Concrete step 2]
3. [Decision point: if X then Y else Z]
4. [Concrete step 3]

**Outputs**:
- [Output 1] → Used in Phase Y
- [Output 2] → Included in final output

**Success Criteria**:
- [ ] [How to know phase succeeded]
- [ ] [What must be true]

**Failure Handling**:
- If [condition]: [fallback action]
- If [condition]: [error message]
```

---

## Step 5: Create Comprehensive Examples (60 min)

### Example 1: Standard Case (30 min)

**Structure**:

```markdown
## Example 1: [TITLE]

### Context
[Describe problem scenario - 2-3 sentences]

### Input
```
[Exact input data/problem description]
```

### Application

#### Phase 1: [NAME]
[Show actual execution - not generic description]
```
[Concrete output from this phase]
```
**Principle 1 Applied**: [How principle was followed]

#### Phase 2: [NAME]
[Show execution]
```
[Output from phase 2]
```
**Principle 2 Applied**: [How principle was followed]

[... all phases ...]

### Final Output
```markdown
[Complete output following template from Step 3]
```

### Validation
- ✅ Principle 1 followed: [Evidence with line numbers]
- ✅ Principle 2 followed: [Evidence]
- ✅ Principle 3 followed: [Evidence]
- ✅ All template sections present
- ✅ Output format matches standard
```

### Example 2: Edge Case (30 min)

Show incomplete information scenario:

```markdown
## Example 2: [TITLE] - Incomplete Information

### Context
[Scenario with missing data]

### Input
```
[Partial input]
```

### Application

[... show phases executed ...]

### Incompleteness Declaration

⚠️ **[FRAMEWORK-NAME] - Incomplete Application**

## What's Missing
- [ ] [Missing item 1]: [Why needed]
- [ ] [Missing item 2]: [Why needed]

## Impact
[What conclusions cannot be drawn]

## How to Obtain
**[Missing item 1]**:
- Method: [How to get this]
- Command: `[command if applicable]`

### Partial Results (with caveats)
[Whatever can be concluded with available info]
```

---

## Step 6: Define Activation Conditions (20 min)

### Explicit Triggers

```yaml
# When user types these
commands:
  - "/[framework-name]"
  - "/[framework-name] [args]"

phrases:
  - "Apply [framework-name] to [problem]"
  - "Use [framework-name] methodology"
  - "Analyze with [framework-name]"
```

### Implicit Triggers

```markdown
## Auto-Suggest Patterns

### Pattern 1: [DESCRIPTION]
**Signals**:
- User mentions: "[keyword1]", "[keyword2]"
- Problem type: [type]
- Context: [context]

**Confidence**: High/Medium/Low

**Suggestion Template**:
> "I recognize this as [problem-type].
> Should I apply [framework-name]?"

### Pattern 2: [DESCRIPTION]
[Similar structure]
```

### Anti-Patterns

```markdown
## Never Activate For

- ❌ [Scenario where framework is overkill]
  - Why: [Simpler approach exists]

- ❌ [Scenario where assumptions don't hold]
  - Why: [Framework not applicable]
```

---

## Step 7: Test with Historical Cases (45 min)

### Find 3-5 Past Problems

Select problems where framework would have applied:
- Problem 1: [Brief description]
- Problem 2: [Brief description]
- Problem 3: [Brief description]

### Apply Framework Retroactively

For each problem:

```markdown
## Retroactive Test: [PROBLEM-ID]

### Original Approach
**What was done**: [Original solution]
**Outcome**: [Result - success/partial/failed]
**Time taken**: X hours

### Framework Approach
**Application**: [Apply framework steps]
**Output**: [Following standardized template]
**Time taken**: Y hours

### Comparison
**Improvements**:
- ✅ Framework found [issue] at step X (missed originally)
- ✅ Framework output more rigorous
- ✅ Framework prevented [error]

**Trade-offs**:
- ⚠️ Framework took Y-X = Z more time
- ⚠️ Framework revealed [complexity not seen before]

**Verdict**: Would framework have improved outcome?
- [ ] Yes - significantly
- [ ] Yes - marginally
- [ ] No - same outcome
- [ ] No - worse outcome
```

### Validate Threshold

**Minimum for production**: 3/5 cases show measurable improvement

---

## Step 8: Create Minimal Skill File (15 min)

```bash
# Create command file
touch .claude/commands/[framework-name].md
```

### Minimal Template

```markdown
---
description: [ONE-LINE DESCRIPTION]
category: framework
---

[2-3 sentence explanation of framework]

**Usage**: `/[framework-name] [ARGS]`

**Principles**:
1. **[Principle 1]**: [Brief description]
2. **[Principle 2]**: [Brief description]
3. **[Principle 3]**: [Brief description]

**Output format**:
```markdown
## [Section 1]
[...]

## [Section 2]
[...]

## [Section N]
[...]
```

**When to use**:
- [Scenario 1]
- [Scenario 2]

**When NOT to use**:
- [Anti-scenario 1]
- [Anti-scenario 2]

Apply framework rigorously following documented methodology in:
`docs/[FRAMEWORK-NAME]-full.md`
```

---

## Step 9: Document Integration (15 min)

### Workflow Context

```markdown
# Integration: [FRAMEWORK-NAME]

## Where It Fits

This framework is used during **[PHASE]** of [OVERALL_PROCESS].

### Before
[Prerequisites - what should be complete]

### During
[Framework application]

### After
[What to do with output - how results feed forward]

## Typical Flow

```
[Preceding command]
  ↓
/[framework-name] [args]  ← This framework
  ↓
[Following action]
```

## Compatibility

**Works with**:
- `/command1`: [How they complement]
- `framework_X`: [How to combine]

**Conflicts with**:
- `approach_Y`: [Why incompatible]
```

---

## Step 10: Production Deployment (20 min)

### Final Validation

```bash
# Use validation checklist
# See tools/validation-checklist.md
```

- [ ] All principles validated with examples
- [ ] Output format documented
- [ ] ≥2 complete examples (standard + edge)
- [ ] Activation conditions defined
- [ ] Workflow mapped completely
- [ ] Quality criteria measurable
- [ ] Tested on ≥3 historical cases
- [ ] Minimal skill file created
- [ ] Full documentation written
- [ ] Integration documented

### Add to CLAUDE.md

```markdown
## Generic Frameworks

### [framework-name]

**Purpose**: [ONE-LINE DESCRIPTION]

**Trigger**: `/[framework-name] [args]` or implicit on [pattern]

**Principles**: [List 3-5]

**When to use**: [Scenarios]

**Documentation**: `docs/[FRAMEWORK-NAME]-full.md`

**Success rate**: [If known from testing]
```

### Document First Use

```markdown
# Framework Application Log

## 2026-02-26: First Production Use
**Problem**: [Description]
**Application time**: X hours
**Outcome**: [Success/partial/failed]
**Notes**: [Lessons learned]
**Framework adjustments**: [If any needed]
```

---

## Success Checklist

Framework is production-ready if:

- [ ] 3-5 core principles defined and validated
- [ ] Standardized output template documented
- [ ] ≥2 complete examples (standard + edge case)
- [ ] Activation conditions clear (explicit + implicit)
- [ ] Workflow completely mapped (all phases)
- [ ] Quality criteria measurable
- [ ] Tested retroactively on ≥3 cases (≥60% show improvement)
- [ ] Minimal command file created
- [ ] Full documentation written
- [ ] Integration with workflow documented
- [ ] Added to `~/.claude/CLAUDE.md`

---

## Time Breakdown

- Step 1 (Identify): 15 min
- Step 2 (Principles): 30 min
- Step 3 (Output): 20 min
- Step 4 (Workflow): 30 min
- Step 5 (Examples): 60 min
- Step 6 (Activation): 20 min
- Step 7 (Testing): 45 min
- Step 8 (Minimal File): 15 min
- Step 9 (Integration): 15 min
- Step 10 (Deploy): 20 min

**Total**: ~4 hours (first framework)
**Subsequent**: ~2 hours (reuse pattern)

---

## What's Next?

### Monitor First Month
- Track how often framework is used
- Collect feedback on effectiveness
- Identify patterns where framework fails
- Document improvements for v1.1

### Refine Based on Use
- Add new examples as encountered
- Clarify ambiguous principles
- Optimize workflow if bottlenecks found
- Expand activation patterns

---

## Troubleshooting

**"Principles too abstract"**
→ Add concrete examples for each
→ Make principles measurable

**"Too many edge cases"**
→ Document top 3 most common
→ Handle others in incompleteness declaration

**"Framework never used"**
→ Check activation conditions too narrow
→ Verify problem pattern common enough
→ Consider if simpler approach exists

**"Takes too long to apply"**
→ Identify bottleneck phases
→ Create shortcuts for simple cases
→ Consider if framework is overkill

---

**Guide Version**: 1.0.0
**For Template**: `generic-framework.md`
**Difficulty**: Intermediate
**Last Updated**: 2026-02-26
