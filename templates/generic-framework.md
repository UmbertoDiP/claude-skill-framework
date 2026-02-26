# Skill Template: Generic Framework/Methodology

> **Purpose**: Template per creare framework generici riutilizzabili come metodologie di lavoro (es. taskgemini, CoVe, minimal-diff)

---

## 📋 Metadata Header

```markdown
---
description: [ONE-LINE DESCRIPTION OF THIS METHODOLOGY]
category: [framework|methodology|analysis|verification]
applicability: [universal|project-specific|domain-specific]
version: 1.0.0
created: [YYYY-MM-DD]
---
```

---

## 1. Framework Summary

**Name**: `[framework-name]`

**Purpose**: [2-3 sentence description of what problem this framework solves]

**Core Principle**: [Single sentence capturing the essence of this framework]

**When to use**:
- [Scenario 1: problem type this addresses]
- [Scenario 2: context where this is most effective]
- [Scenario 3: specific trigger conditions]

**When NOT to use**:
- [Anti-pattern 1: situations where this framework is not appropriate]
- [Anti-pattern 2: simpler alternatives for trivial cases]

---

## 2. Foundational Principles

### Principle 1: [PRINCIPLE_NAME]
- **Definition**: [What this principle means]
- **Rationale**: [Why this principle is important]
- **Application**: [How to apply this in practice]
- **Example**:
  - ✅ Good: [Concrete example following this principle]
  - ❌ Bad: [Concrete example violating this principle]

### Principle 2: [PRINCIPLE_NAME]
- **Definition**: [What this principle means]
- **Constraint**: [What this principle prohibits]
- **Benefit**: [What you gain by following this]

### Principle 3: [PRINCIPLE_NAME]
- **Definition**: [What this principle means]
- **Measurement**: [How to verify you're following this principle]
- **Trade-off**: [What you sacrifice for this principle]

### Principle 4: [PRINCIPLE_NAME]
- **Definition**: [What this principle means]
- **Scope**: [Where this principle applies]
- **Exception**: [Rare cases where this can be relaxed]

---

## 3. Standardized Output Format

> **CRITICAL**: All applications of this framework MUST produce output following this exact structure

```markdown
## [SECTION_1_NAME]

[What goes in this section]
[Expected format/structure]

## [SECTION_2_NAME]

[What goes in this section]
[Expected format/structure]

**Example**:
- [Example_item_1]
- [Example_item_2]

## [SECTION_3_NAME]

[What goes in this section]

```[CODE_OR_DATA_FORMAT]
[Example content]
```

## [SECTION_4_NAME]

[What goes in this section]
[Expected format/structure]
```

---

## 4. Activation Conditions

### 4.1 Explicit Activation

**Trigger phrases**:
- "[phrase1]"
- "[phrase2]"
- "[framework-name]"

**User commands**:
```
/[framework-name]
/[framework-name] [OPTIONAL_ARGS]
"Apply [framework-name] to [PROBLEM]"
```

### 4.2 Implicit Activation

**Automatic triggers** (Claude recognizes and suggests):
1. **Pattern 1**: [Description of when to auto-suggest]
   - Signal: [What user message indicates this]
   - Threshold: [How strong signal must be]

2. **Pattern 2**: [Description of when to auto-suggest]
   - Context: [What context indicates this is appropriate]
   - Validation: [How to confirm this is correct framework]

3. **Pattern 3**: [Description of when to auto-suggest]
   - Keyword density: [Specific keywords present]
   - Task complexity: [Minimum complexity requiring this framework]

### 4.3 Anti-Activation Rules

**Never activate for**:
- [Scenario where framework is overkill]
- [Scenario where simpler approach exists]
- [Scenario where framework assumptions don't hold]

**Validation question** (before activating implicitly):
> "Is this problem complex enough to justify [framework-name]?"
> If no → Use standard approach

---

## 5. Execution Workflow

### Phase 1: [PHASE_NAME]
**Goal**: [What this phase accomplishes]

**Inputs**:
- [Required_input_1]
- [Required_input_2]
- [Optional_input_3]

**Actions**:
1. [Concrete step 1]
2. [Concrete step 2]
3. [Concrete step 3]

**Outputs**:
- [Output_1] → Used in Phase X
- [Output_2] → Used in Phase Y

**Success criteria**:
- [ ] [Criterion 1]
- [ ] [Criterion 2]

**If phase fails**:
- [Fallback action or error message]

---

### Phase 2: [PHASE_NAME]
**Goal**: [What this phase accomplishes]

**Prerequisites**: Phase 1 completed successfully

**Actions**:
1. [Concrete step 1]
2. [Concrete step 2]

**Key decision point**:
> If [CONDITION], then [ACTION_A], else [ACTION_B]

**Outputs**:
- [Output_1]
- [Output_2]

---

### Phase 3: [PHASE_NAME]
**Goal**: [What this phase accomplishes]

**Actions**:
1. [Concrete step 1]
2. [Concrete step 2]

**Quality gates**:
- [ ] [Quality_check_1]
- [ ] [Quality_check_2]

**Outputs**:
- Final deliverable: [DESCRIPTION]

---

### Phase 4: [PHASE_NAME] (Optional)
**Goal**: [What this phase accomplishes]

**When to execute**:
- [Condition requiring this phase]

**Actions**:
1. [Concrete step 1]
2. [Concrete step 2]

---

## 6. Quality Criteria

### 6.1 Completeness Checklist

Before considering output complete:

- [ ] All required sections present in output
- [ ] All principles respected
- [ ] Output follows standardized format (section 3)
- [ ] Validation criteria met (see 6.2)
- [ ] Edge cases considered (see 6.3)

### 6.2 Validation Criteria

Output is **valid** if:
1. [Criterion_1]: [Description + measurement]
2. [Criterion_2]: [Description + measurement]
3. [Criterion_3]: [Description + measurement]

Output is **invalid** if:
- [Anti-criterion_1]: [What makes output unacceptable]
- [Anti-criterion_2]: [What makes output unacceptable]

### 6.3 Edge Case Handling

**Edge case 1**: [Description]
- **Detection**: [How to recognize this case]
- **Handling**: [What to do differently]

**Edge case 2**: [Description]
- **Detection**: [How to recognize this case]
- **Handling**: [What to do differently]

---

## 7. Incompleteness Declaration

> **CRITICAL**: If framework cannot be fully applied due to missing information, MUST declare explicitly

### Template for Incomplete Application

```markdown
⚠️ **[FRAMEWORK-NAME] - Incomplete Application**

## What's Missing

- [ ] [Missing_item_1]: [Why it's needed]
- [ ] [Missing_item_2]: [Why it's needed]
- [ ] [Missing_item_3]: [Why it's needed]

## Impact on Analysis

[Explain what conclusions cannot be drawn without missing items]

## How to Obtain Missing Information

**[Missing_item_1]**:
- Method: [How to get this]
- Command: `[command if applicable]`
- Expected output: [What to look for]

**[Missing_item_2]**:
- Method: [How to get this]
- Alternative: [If primary method unavailable]

## Partial Results (with caveats)

[Present whatever conclusions CAN be drawn with available information]
[Clearly mark assumptions and limitations]
```

---

## 8. Integration with Existing Workflow

### 8.1 Workflow Context

This framework fits into the standard workflow at:

**Phase**: [Which phase of bug resolution / development cycle]

**Preceding steps**:
1. [What should be done before applying this framework]
2. [Prerequisites that must be satisfied]

**Following steps**:
1. [What typically happens after this framework completes]
2. [How results feed into next phase]

### 8.2 Compatibility with Other Tools

**Works well with**:
- `/command1`: [How they complement each other]
- `/command2`: [How they complement each other]
- `framework_X`: [How to combine them]

**Conflicts with**:
- `approach_Y`: [Why they're incompatible]

**Sequential usage**:
```
Step 1: /[other-command]
  ↓
Step 2: /[framework-name]  ← This framework
  ↓
Step 3: [next-action]
```

---

## 9. Comparison with Alternatives

### 9.1 vs. Standard Approach

| Aspect | Standard Approach | [Framework-Name] |
|--------|-------------------|------------------|
| **Rigor** | [Description] | [Description] |
| **Speed** | [Description] | [Description] |
| **Output format** | [Description] | [Description] |
| **Best for** | [Use case] | [Use case] |
| **Overkill for** | [Use case] | [Use case] |

### 9.2 vs. Similar Framework

| Aspect | [Similar-Framework] | [Framework-Name] |
|--------|---------------------|------------------|
| **Focus** | [Description] | [Description] |
| **Constraint** | [Description] | [Description] |
| **Output** | [Description] | [Description] |
| **When to use** | [Scenario] | [Scenario] |

---

## 10. Examples

### Example 1: [EXAMPLE_NAME]

**Context**: [Scenario description]

**Input**:
```
[Example input data/problem description]
```

**Application of framework**:

#### Phase 1: [PHASE_NAME]
```
[Show actual execution of phase 1 for this example]
```

#### Phase 2: [PHASE_NAME]
```
[Show actual execution of phase 2 for this example]
```

#### Phase 3: [PHASE_NAME]
```
[Show actual execution of phase 3 for this example]
```

**Final Output**:
```markdown
[Complete output following standardized format]
```

**Validation**:
- ✅ [Criterion_1] satisfied: [Proof]
- ✅ [Criterion_2] satisfied: [Proof]

---

### Example 2: [EXAMPLE_NAME] (Edge Case)

**Context**: [Scenario description - includes edge case]

**Input**:
```
[Example input with incomplete information]
```

**Application of framework**:

[...show how framework handles incomplete information using Incompleteness Declaration template...]

**Partial Output**:
```markdown
[Output with explicit caveats and limitations]
```

---

## 11. Metrics and Success Rate

### 11.1 Effectiveness Metrics

This framework is **effective** when:
- [Metric_1]: [Target value or threshold]
- [Metric_2]: [Target value or threshold]
- [Metric_3]: [Target value or threshold]

**Historical performance** (if applicable):
```
Success rate: X%
False positives: Y%
Time saved: Z minutes per application
Regression prevention: W% fewer bugs after using framework
```

### 11.2 When Framework Fails

**Common failure modes**:
1. **Failure mode 1**: [Description]
   - Cause: [Why it fails]
   - Detection: [How to recognize failure]
   - Recovery: [What to do instead]

2. **Failure mode 2**: [Description]
   - Cause: [Why it fails]
   - Mitigation: [How to prevent this failure]

---

## 12. Training and Adoption

### 12.1 Learning Curve

**Beginner** (first 1-3 uses):
- Focus on: [Core principles to understand first]
- Common mistakes: [What beginners get wrong]
- Simplified workflow: [Streamlined version for beginners]

**Intermediate** (4-10 uses):
- Master: [Advanced techniques to learn]
- Edge cases: [Start handling edge cases from section 6.3]

**Expert** (10+ uses):
- Adaptations: [How to adapt framework to novel situations]
- Combinations: [How to combine with other frameworks]

### 12.2 Teaching This Framework

**To teach someone this framework**:

1. **Start with**: [Which section to read first]
2. **Then**: [Which section provides foundation]
3. **Practice with**: Example 1 (simple case)
4. **Then try**: Example 2 (edge case)
5. **Master checklist**: [Validation that framework is internalized]

---

## 13. Evolution and Updates

### 13.1 Version History

```
v1.0.0 (YYYY-MM-DD): Initial framework design
v1.1.0 (YYYY-MM-DD): Added [FEATURE/PRINCIPLE]
v1.2.0 (YYYY-MM-DD): Fixed [ISSUE/AMBIGUITY]
```

### 13.2 Future Improvements

**Planned enhancements**:
- [ ] [Improvement_1]: [Why it would help]
- [ ] [Improvement_2]: [Why it would help]

**Open questions**:
- [Question_1]: [What's unclear or needs refinement]
- [Question_2]: [What needs more testing]

### 13.3 Feedback Loop

**Report issues with this framework**:
- Path: `materiale-extra/docs/[framework-name]-issues.md`
- Format: `[DATE] - [ISSUE_DESCRIPTION] - [PROPOSED_FIX]`

---

## 14. Implementation Template (Minimal Version)

For quick reference, minimal skill file:

```markdown
# File: .claude/commands/[framework-name].md

---
description: [ONE-LINE DESCRIPTION]
---

[Brief 2-3 sentence explanation of framework]

**Usage**: `/[framework-name] [ARGS]`

**Principles**:
1. [Principle_1]: [Brief description]
2. [Principle_2]: [Brief description]
3. [Principle_3]: [Brief description]

**Output format**:
```markdown
## [Section_1]
[...]

## [Section_2]
[...]
```

**When to use**:
- [Scenario_1]
- [Scenario_2]

**When NOT to use**:
- [Anti-scenario_1]

Apply this framework rigorously following all principles.
```

---

## 15. Related Frameworks

- **[Related_Framework_1]**: [How it relates, when to use instead]
- **[Related_Framework_2]**: [How it complements this framework]
- **[Related_Framework_3]**: [How to combine them]

---

## 📌 Quick Start

To create a new generic framework skill:

1. **Copy this template** to `materiale-extra/docs/[NEW-FRAMEWORK].md`
2. **Define principles** (section 2) - these are the core rules
3. **Standardize output** (section 3) - exact structure required
4. **Define activation** (section 4) - when to use this framework
5. **Map workflow** (section 5) - step-by-step execution
6. **Create examples** (section 10) - at least 2, including edge case
7. **Document incompleteness handling** (section 7)
8. **Add to** `~/.claude/CLAUDE.md` if command-line skill
9. **Create minimal version** in `.claude/commands/` if applicable

---

## ✅ Template Validation Checklist

Before considering this framework complete:

- [ ] All `[PLACEHOLDERS]` replaced with actual content
- [ ] At least 3 foundational principles defined (section 2)
- [ ] Standardized output format with exact structure (section 3)
- [ ] Clear activation conditions (explicit + implicit) (section 4)
- [ ] Workflow with at least 3 phases (section 5)
- [ ] Quality criteria measurable (section 6)
- [ ] Incompleteness declaration template (section 7)
- [ ] At least 2 complete examples (section 10)
- [ ] Comparison with alternatives (section 9)
- [ ] Integration with workflow documented (section 8)
- [ ] All principles tested with real cases

---

**Template Version**: 1.0.0
**Last Updated**: 2026-02-26
**Based on**: `taskgemini`, `CoVe`, `minimal-diff`, `autonomous-debug`
