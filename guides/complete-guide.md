# Skill Generator Guide: From Concept to Production

> **Purpose**: Step-by-step guide to create production-ready skills/commands using the templates

---

## 🎯 Overview

This guide walks you through creating two types of skills:

1. **Client-Specific Skills** (e.g., `/fattura`, `/timesheet`) - Automate recurring tasks for specific clients
2. **Generic Framework Skills** (e.g., `taskgemini`, `CoVe`) - Reusable methodologies/approaches

**Time to create**:
- Client-specific: 30-60 minutes
- Generic framework: 2-4 hours

---

## 📋 Prerequisites

Before starting:

- [ ] Template files available:
  - `materiale-extra/docs/SKILL-TEMPLATE-CLIENT-SPECIFIC.md`
  - `materiale-extra/docs/SKILL-TEMPLATE-FRAMEWORK-GENERIC.md`
- [ ] Access to `.claude/commands/` directory
- [ ] Test data available (real client documents or problem examples)

---

## Path 1: Creating a Client-Specific Skill

### Step 1: Identify the Need

**Ask yourself**:
- Is this a recurring task for a specific client?
- Does it involve data extraction/transformation with client-specific rules?
- Can the process be fully automated?
- Are there embedded constants (emails, IDs, templates)?

**Example scenarios**:
- ✅ Generate monthly invoice from client purchase order
- ✅ Extract data from client report and reformat
- ✅ Submit data to client API with specific authentication
- ❌ One-time manual analysis (not worth automation)

---

### Step 2: Gather Client Information

Create a sheet with:

```yaml
# File: materiale-extra/[CLIENT]/client-data.yaml

client_name: "[FULL_LEGAL_NAME]"
client_code: "[SHORT_CODE]"
contact_email: "[EMAIL]"
fiscal_codes:
  vat_id: "[VAT_NUMBER]"
  tax_id: "[TAX_ID]"
  sdi_code: "[ELECTRONIC_INVOICE_CODE]"  # Italy

templates:
  email_subject: "[TEMPLATE]"
  email_body: |
    [MULTILINE_TEMPLATE]

  output_description: "[TEMPLATE]"

calculation_rules:
  rule_1:
    name: "[RULE_NAME]"
    formula: "[FORMULA]"
    rounding: "[UP|DOWN|NEAREST]"
    example:
      input: "[EXAMPLE_INPUT]"
      output: "[EXPECTED_OUTPUT]"
```

**How to gather**:
- Review past documents/emails with client
- Ask user for missing information
- Document business rules explicitly

---

### Step 3: Create Skill File

**Copy template**:
```bash
cp materiale-extra/docs/SKILL-TEMPLATE-CLIENT-SPECIFIC.md \
   .claude/commands/[new-command].md
```

**Fill sections in order**:

1. **Metadata** (1 min)
   ```yaml
   description: "Generate [OUTPUT] from [INPUT] for [CLIENT]"
   client: "[CLIENT_CODE]"
   category: "automation"
   ```

2. **Usage examples** (5 min)
   - Write 3 realistic examples with real paths
   - Include edge cases (optional parameters)

3. **Step-by-step workflow** (15 min)
   - Document EXACT phases from input to output
   - Include validation steps
   - Add error handling

4. **Embed client data** (10 min)
   - Copy from `client-data.yaml`
   - Ensure NO user input needed for constants

5. **Business rules** (15 min)
   - Document each calculation/transformation
   - Provide concrete examples
   - Explain rationale (why client requires this)

6. **Output format** (10 min)
   - Show exact template structure
   - Include all fields
   - Provide example with real data

---

### Step 4: Create Test Cases

**Create test file**:
```bash
materiale-extra/[CLIENT]/tests/test-cases.md
```

**Document**:

```markdown
# Test Cases: /[command-name]

## Test 1: Happy Path
**Input**: `[PATH_TO_SAMPLE_DOCUMENT]`
**Expected output**:
```
[EXACT_EXPECTED_OUTPUT]
```
**Validation**:
- [ ] Field A extracted correctly: [VALUE]
- [ ] Calculation B correct: [VALUE]
- [ ] Output format matches template

## Test 2: Edge Case (Missing Field)
**Input**: Document with missing [FIELD_NAME]
**Expected behavior**: Error message + instructions
**Expected output**:
```
❌ ERROR: Cannot extract [FIELD_NAME]
Solution: [INSTRUCTIONS]
```

## Test 3: Edge Case (Calculation Boundary)
**Input**: [BOUNDARY_CONDITION]
**Expected output**: [EXPECTED_RESULT]
**Validation**: Rounding rule applied correctly
```

---

### Step 5: Test with Real Data

1. **Obtain sample document** from client
2. **Execute command** manually following documented steps
3. **Verify each phase**:
   - Phase 1 (validation): ✅ / ❌
   - Phase 2 (extraction): ✅ / ❌ [If ❌: what's missing?]
   - Phase 3 (transformation): ✅ / ❌ [If ❌: which rule failed?]
   - Phase 4 (output): ✅ / ❌ [If ❌: format mismatch where?]

4. **Refine rules** based on failures
5. **Repeat** until all test cases pass

---

### Step 6: Document in Global CLAUDE.md

Add to `~/.claude/CLAUDE.md` under **Slash Commands** section:

```markdown
#### N. /[command-name]

**Usage**: `/[command-name] "[INPUT]"`

**Purpose**: [ONE-LINE DESCRIPTION]

**Trigger keywords**: "[keyword1]", "[keyword2]", "[CLIENT_NAME]"

**Example**:
```
/[command-name] "C:\Path\To\File.pdf"
```

**Output**: [BRIEF_OUTPUT_DESCRIPTION]

**Time savings**: X min per execution

**Client**: [CLIENT_NAME]

---
```

---

### Step 7: Production Deployment

**Checklist before marking complete**:

- [ ] All template placeholders replaced
- [ ] Client data fully embedded (no manual input needed)
- [ ] At least 3 test cases documented
- [ ] All test cases passed with real data
- [ ] Error messages clear and actionable
- [ ] Output matches client requirements exactly
- [ ] Command added to `~/.claude/CLAUDE.md`
- [ ] History file created: `materiale-extra/[CLIENT]/history.md`

**First production use**:
1. User executes command
2. Monitor output carefully
3. Verify user confirms output is correct
4. Log execution: `materiale-extra/[CLIENT]/logs/[DATE].log`

---

## Path 2: Creating a Generic Framework Skill

### Step 1: Identify the Pattern

**Ask yourself**:
- Is there a recurring problem type that lacks a systematic approach?
- Can I define clear principles/rules that always apply?
- Does following this framework consistently produce better results?
- Is this reusable across projects/contexts?

**Example scenarios**:
- ✅ Methodology for root-cause analysis of bugs
- ✅ Verification protocol for critical decisions
- ✅ Style guide for minimal code changes
- ❌ Project-specific workflow (not generic enough)

---

### Step 2: Define Core Principles

**Start with principles sheet**:

```markdown
# Framework: [NAME]

## Core Principles (3-5 rules)

### Principle 1: [NAME]
- **What**: [One sentence definition]
- **Why**: [Rationale - what problem does this solve?]
- **How**: [How to apply this in practice]
- **Example**:
  - ✅ Following this: [Concrete example]
  - ❌ Violating this: [Concrete example]

### Principle 2: [NAME]
[...same structure...]

### Principle 3: [NAME]
[...same structure...]
```

**Validate principles**:
- [ ] Each principle is falsifiable (can be checked)
- [ ] Principles don't conflict with each other
- [ ] Principles are independent (not redundant)
- [ ] Each principle addresses a specific failure mode

---

### Step 3: Standardize Output Format

**Design exact output structure**:

```markdown
# Output Template: [FRAMEWORK-NAME]

## Section 1: [NAME]
**Purpose**: [What this section accomplishes]
**Content**: [What goes here]
**Format**: [Markdown structure, code blocks, etc.]

## Section 2: [NAME]
**Purpose**: [What this section accomplishes]
**Content**: [What goes here]

## Section 3: [NAME]
**Purpose**: [What this section accomplishes]
**Format**: [Exact format requirement]

[...additional sections...]
```

**Why standardization matters**:
- Consistency across applications
- Easy to validate completeness
- Can be parsed/automated
- Clear expectations for user

---

### Step 4: Map Execution Workflow

**Document phases**:

```markdown
# Workflow: [FRAMEWORK-NAME]

## Phase 1: [NAME]
**Trigger**: [What starts this phase]
**Input**: [What's needed]
**Process**:
1. [Concrete step]
2. [Concrete step]
3. [Decision point: if X then Y else Z]
**Output**: [What's produced]
**Success criteria**: [How to know phase succeeded]

## Phase 2: [NAME]
**Prerequisites**: [Phase 1 completed]
**Input**: [Output from Phase 1]
[...same structure...]

[...additional phases...]
```

**Validation**:
- [ ] Phases are sequential (no circular dependencies)
- [ ] Each phase has clear inputs and outputs
- [ ] Success criteria are measurable
- [ ] Failure modes documented

---

### Step 5: Create Comprehensive Examples

**Minimum 2 examples required**:

1. **Example 1: Standard Case**
   - Show framework applied to typical problem
   - Walk through ALL phases
   - Show exact output following template

2. **Example 2: Edge Case**
   - Show incomplete information scenario
   - Demonstrate incompleteness declaration
   - Show partial results with caveats

**Structure**:

```markdown
## Example 1: [TITLE]

### Context
[Scenario description - 2-3 sentences]

### Input
```
[Exact input data/problem]
```

### Application

#### Phase 1: [NAME]
[Show actual execution - not generic description]
```
[Output from phase 1]
```

#### Phase 2: [NAME]
[Show actual execution]
```
[Output from phase 2]
```

[...all phases...]

### Final Output
```markdown
[Complete output following standardized format from Step 3]
```

### Validation
- ✅ Principle 1 followed: [Proof - cite line numbers, evidence]
- ✅ Principle 2 followed: [Proof]
- ✅ All sections present
- ✅ Output format matches template
```

---

### Step 6: Define Activation Conditions

**Explicit triggers** (user commands):
```yaml
commands:
  - "/[framework-name]"
  - "/[framework-name] [ARGS]"

phrases:
  - "Apply [framework-name] to [problem]"
  - "Use [framework-name] methodology"
  - "Analyze with [framework-name]"
```

**Implicit triggers** (auto-suggest):

```markdown
## Automatic Activation Patterns

### Pattern 1: [DESCRIPTION]
**Signals**:
- User mentions: "[keyword1]", "[keyword2]"
- Problem type: [type]
- Context: [context]

**Confidence threshold**: [high|medium|low]

**Template suggestion**:
> "I recognize this as a [problem-type].
> Should I apply [framework-name] methodology?"

### Pattern 2: [DESCRIPTION]
[...same structure...]
```

**Anti-patterns** (never activate):
```markdown
- ❌ [Scenario 1]: [Why framework is inappropriate]
- ❌ [Scenario 2]: [Simpler alternative exists]
```

---

### Step 7: Test with Historical Cases

**Retroactive testing**:

1. **Find 3-5 past problems** where this framework would have applied
2. **Apply framework** to each case retroactively
3. **Compare results**:
   - Did framework identify root cause faster?
   - Did framework prevent errors that occurred?
   - Was output more complete/rigorous?

**Document results**:

```markdown
# Validation: [FRAMEWORK-NAME]

## Test Case 1: [TICKET-ID or PROBLEM-NAME]
**Original approach**: [What was done]
**Original result**: [Outcome]
**Framework approach**: [Applied retroactively]
**Framework result**: [Output following template]
**Comparison**:
- ✅ Framework found issue at line X (missed in original)
- ✅ Framework output was more rigorous
- ❌ Framework took 10min longer (acceptable trade-off)

**Verdict**: [Would framework have improved outcome? Yes/No/Marginal]

[...repeat for all test cases...]

## Summary
- Cases improved: X / Y
- Average time increase: Z minutes
- Errors prevented: W
- **Conclusion**: [Is framework validated for production?]
```

**Threshold for production**: At least 3/5 cases show measurable improvement

---

### Step 8: Create Minimal Skill File

**Create command file**:
```bash
.claude/commands/[framework-name].md
```

**Use minimal template** (section 14 from template):

```markdown
---
description: [ONE-LINE DESCRIPTION]
category: framework
---

[2-3 sentence explanation]

**Usage**: `/[framework-name] [ARGS]`

**Principles**:
1. [Principle 1]
2. [Principle 2]
3. [Principle 3]

**Output format**:
```markdown
## [Section 1]
[...]
## [Section 2]
[...]
```

**When to use**: [Scenarios]

**When NOT to use**: [Anti-scenarios]

Apply framework rigorously following documented methodology in:
`materiale-extra/docs/[FRAMEWORK-NAME].md`
```

---

### Step 9: Document Integration

**Add to workflow documentation**:

```markdown
# Integration: [FRAMEWORK-NAME]

## Workflow Context
This framework is used during **[PHASE]** of [PROCESS_NAME].

### Before
1. [Prerequisites]
2. [What should be complete]

### During
[Framework application]

### After
1. [What to do with output]
2. [How results feed into next phase]

## Typical Flow
```
[Command 1]
  ↓
[Command 2]
  ↓
/[framework-name]  ← This framework
  ↓
[Next action]
```

## Compatibility
- **Works with**: [List compatible tools/frameworks]
- **Replaces**: [List what this supersedes]
- **Conflicts with**: [List incompatible approaches]
```

---

### Step 10: Production Deployment

**Checklist**:

- [ ] All principles validated with examples
- [ ] Standardized output format documented
- [ ] At least 2 complete examples (standard + edge case)
- [ ] Activation conditions defined (explicit + implicit)
- [ ] Workflow mapped with all phases
- [ ] Quality criteria measurable
- [ ] Tested retroactively on 3+ cases
- [ ] Minimal skill file created in `.claude/commands/`
- [ ] Full documentation in `materiale-extra/docs/`
- [ ] Added to `~/.claude/CLAUDE.md`
- [ ] Integration with workflow documented

**First production use**:
1. Monitor application carefully
2. Verify all phases executed
3. Validate output completeness
4. Measure time vs. standard approach
5. Document in `materiale-extra/docs/[framework-name]-cases.md`

---

## 🔄 Maintenance and Evolution

### When to Update a Skill

**Client-specific skills**:
- Client changes template format
- New calculation rules added
- Client contact info changes
- Errors discovered in production use

**Generic frameworks**:
- Principle violation discovered
- New edge case found
- Better workflow identified
- Conflict with other framework

### Update Process

1. **Document issue**:
   ```markdown
   # Issue Log: [SKILL-NAME]

   ## [DATE]: [ISSUE-TITLE]
   **Severity**: [Critical|High|Medium|Low]
   **Description**: [What went wrong]
   **Root cause**: [Why it happened]
   **Proposed fix**: [How to address]
   **Impact**: [Who/what is affected]
   ```

2. **Update skill file**:
   - Increment version number
   - Add to version history
   - Update affected sections
   - Add new test case

3. **Re-validate**:
   - Run all test cases
   - Verify no regression
   - Test new scenario

4. **Update documentation**:
   - Sync `~/.claude/CLAUDE.md`
   - Update `materiale-extra/docs/[SKILL-NAME].md`
   - Notify users (if shared)

---

## 📊 Success Metrics

### Client-Specific Skills

**Success indicators**:
- ✅ Used at least monthly
- ✅ Saves ≥10 minutes per use
- ✅ Zero manual corrections needed
- ✅ Client confirms output correctness

**Failure indicators**:
- ❌ Errors in >20% of executions
- ❌ Requires manual verification each time
- ❌ Client rejects output format
- ❌ Not used in 3+ months (consider deprecation)

### Generic Frameworks

**Success indicators**:
- ✅ Applied to ≥5 different problems
- ✅ Measurably improves outcomes (fewer bugs, faster resolution)
- ✅ Adopted by user without prompting
- ✅ Output consistently meets quality criteria

**Failure indicators**:
- ❌ Frequently violated or skipped
- ❌ Output deemed "overkill" or unnecessary
- ❌ Simpler approach achieves same results
- ❌ Not used in 2+ months (revisit applicability)

---

## 🎓 Training New Users

### For Client-Specific Skills

**Show user**:
1. Trigger keywords that auto-suggest command
2. How to find sample document
3. How to execute command
4. How to verify output
5. What to do if error occurs

**Practice**:
- Walk through Example 1 from skill docs
- Execute on real data together
- Review output field-by-field

### For Generic Frameworks

**Teach**:
1. **Start with principles** (section 2 of framework docs)
2. **Show Example 1** (standard case)
3. **Explain each phase** of workflow
4. **Practice with Example 2** (edge case)
5. **Apply to new problem** together

**Mastery checklist**:
- [ ] Can explain all principles
- [ ] Can identify when to use framework
- [ ] Can identify when NOT to use framework
- [ ] Can produce output matching standardized format
- [ ] Can handle incomplete information scenario

---

## 🗂️ Organizing Skills

### Directory Structure

```
materiale-extra/
├── docs/
│   ├── SKILL-TEMPLATE-CLIENT-SPECIFIC.md
│   ├── SKILL-TEMPLATE-FRAMEWORK-GENERIC.md
│   ├── SKILL-GENERATOR-GUIDE.md  ← You are here
│   ├── [CLIENT-SKILL-1].md
│   ├── [FRAMEWORK-1].md
│   └── SKILLS-INDEX.md  ← Central index
│
├── [CLIENT]/
│   ├── client-data.yaml
│   ├── history.md
│   ├── logs/
│   └── tests/
│       └── test-cases.md
│
└── scripts/
    ├── [client-skill-helper].ps1
    └── [framework-validation].sh

.claude/
└── commands/
    ├── [client-skill-1].md
    ├── [client-skill-2].md
    ├── [framework-1].md
    └── [framework-2].md

~/.claude/
└── CLAUDE.md  ← Global reference
```

### Skills Index

**Create**: `materiale-extra/docs/SKILLS-INDEX.md`

```markdown
# Skills Index

## Client-Specific Skills

| Command | Client | Purpose | Last Updated |
|---------|--------|---------|--------------|
| `/fattura` | Experis | Generate invoice from purchase order | 2026-02-16 |
| `/timesheet` | Experis | Generate Excel timesheet | 2025-11-28 |
| `/[new]` | [CLIENT] | [PURPOSE] | [DATE] |

## Generic Frameworks

| Framework | Category | Purpose | Last Updated |
|-----------|----------|---------|--------------|
| `taskgemini` | Bug Analysis | Root-cause analysis of bugs | 2026-01-16 |
| `CoVe` | Verification | Chain of Verification for critical tasks | [DATE] |
| `minimal-diff` | Code Style | Preserve formatting during fixes | 2026-02-02 |
| `[new]` | [CATEGORY] | [PURPOSE] | [DATE] |

## Deprecated Skills

| Command | Reason | Deprecated Date | Replacement |
|---------|--------|-----------------|-------------|
| `/old-command` | Client contract ended | 2025-XX-XX | N/A |
```

---

## ⚡ Quick Reference

### "I need to create a client-specific skill NOW"

**15-minute fast track**:

1. **Copy template** (1 min)
   ```bash
   cp materiale-extra/docs/SKILL-TEMPLATE-CLIENT-SPECIFIC.md \
      .claude/commands/new-command.md
   ```

2. **Fill critical sections** (10 min):
   - Section 1: Summary
   - Section 2: Usage examples
   - Section 4: Client data (P.IVA, email, template)
   - Section 5: Output format

3. **Test once** (3 min):
   - Execute manually on real data
   - Verify output correct

4. **Deploy** (1 min):
   - Add to `~/.claude/CLAUDE.md` slash commands

**Refine later**: Add full error handling, edge cases, comprehensive tests

---

### "I need to create a framework skill NOW"

**1-hour fast track**:

1. **Define 3 core principles** (15 min)
2. **Design output template** (10 min)
3. **Create 1 complete example** (20 min)
4. **Write minimal skill file** (10 min)
5. **Test on 1 real case** (5 min)

**Refine later**: Additional examples, edge cases, workflow integration

---

## 📚 Additional Resources

- **Template: Client-Specific**: `materiale-extra/docs/SKILL-TEMPLATE-CLIENT-SPECIFIC.md`
- **Template: Framework**: `materiale-extra/docs/SKILL-TEMPLATE-FRAMEWORK-GENERIC.md`
- **Example Client Skill**: `.claude/commands/fattura.md`
- **Example Framework**: `materiale-extra/docs/SKILL-TASKGEMINI.md`
- **Global Reference**: `~/.claude/CLAUDE.md`

---

## ✅ Completion Checklist

You've successfully created a skill when:

### For Client-Specific Skills:
- [ ] Command file exists in `.claude/commands/`
- [ ] All client data embedded (no user input for constants)
- [ ] At least 3 test cases documented
- [ ] Tested with real client data
- [ ] Added to `~/.claude/CLAUDE.md`
- [ ] History file created in `materiale-extra/[CLIENT]/`

### For Generic Frameworks:
- [ ] Full documentation in `materiale-extra/docs/`
- [ ] At least 3 principles defined and validated
- [ ] Standardized output format documented
- [ ] At least 2 complete examples (standard + edge)
- [ ] Tested retroactively on 3+ cases
- [ ] Minimal command file in `.claude/commands/`
- [ ] Added to `~/.claude/CLAUDE.md`
- [ ] Integration with workflow documented

---

**Guide Version**: 1.0.0
**Last Updated**: 2026-02-26
**Maintainer**: Claude Code Skill Framework Team
