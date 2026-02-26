# Step-by-Step Guide: Client-Specific Skill

> **Time**: 30-60 minutes | **Difficulty**: Beginner

---

## Overview

Create a command that automates recurring client tasks (invoices, reports, data extraction).

**Example Output**: `/invoice "order.pdf"` → Generates complete invoice template

---

## Step 1: Gather Client Information (10 min)

### Create Client Data File

```bash
# Create data file
mkdir -p project-setup/client-data
touch project-setup/client-data/[CLIENT_NAME].yaml
```

### Fill Template

```yaml
# project-setup/client-data/[CLIENT_NAME].yaml

client_info:
  legal_name: "[FULL LEGAL NAME]"
  short_code: "[SHORT_CODE]"
  contact_email: "[email@client.com]"

fiscal_data:
  vat_id: "[VAT_NUMBER]"
  tax_id: "[TAX_ID]"

templates:
  email_subject: "[Subject template with {PLACEHOLDERS}]"
  email_body: |
    Dear [CLIENT],

    [Standard email text]

  output_description: |
    [Standard description]
    Reference: {ORDER_NUMBER}
    Period: {MONTH} {YEAR}

calculation_rules:
  rule_1:
    name: "Calculate Days Worked"
    formula: "Total Amount ÷ Daily Rate"
    rounding: "DOWN"
    example:
      input: "1234.56 ÷ 100"
      output: "12 days (not 12.34)"
```

**Sources**: Past documents, emails, contracts

---

## Step 2: Copy and Setup Template (2 min)

```bash
# Copy template
cp templates/client-specific-skill.md .claude/commands/[command-name].md

# Example
cp templates/client-specific-skill.md .claude/commands/invoice.md
```

---

## Step 3: Fill Template Sections (20 min)

### 3.1 Metadata (2 min)

```yaml
---
description: "Generate invoice from [CLIENT] purchase order"
client: "[CLIENT_CODE]"
category: "automation"
version: 1.0.0
created: 2026-02-26
---
```

### 3.2 Command Summary (3 min)

```markdown
**Name**: `/[command-name]`

**Purpose**: [What this command does in 2-3 sentences]

**When to use**:
- [Scenario 1: e.g., monthly invoicing]
- [Scenario 2: e.g., received purchase order]
- [Scenario 3: e.g., client requests report]

**Trigger keywords**: "[keyword1]", "[keyword2]", "[CLIENT_NAME]"
```

### 3.3 Usage Examples (3 min)

```markdown
**Syntax**:
```
/[command-name] "[PATH_TO_INPUT]"
```

**Examples**:
```
/[command-name] "C:\Downloads\order_12345.pdf"
/[command-name] "/home/user/documents/report.xlsx"
```
```

### 3.4 What It Does (5 min)

Map exact phases:

```markdown
### Phase 1: Input Validation
- Verify file exists at path
- Check file format (PDF/Excel/JSON)
- Validate file size (< 10MB recommended)
- **If fails**: Show error + instructions

### Phase 2: Data Extraction
Extract these fields:
- Order Number: [location in document]
- Total Amount: [location]
- Date: [location]
- Reference Period: [location]

### Phase 3: Data Transformation
Apply business rules:
- Rule 1: Calculate days = Amount ÷ Rate, round DOWN
- Rule 2: Validate range (min X, max Y)
- Rule 3: Format currency (2 decimals)

### Phase 4: Output Generation
Generate output using client template:
```
[Show exact output format]
```

### Phase 5: Persistence (optional)
- Save to: `output/invoices/[FILENAME]`
- Update history: `client-data/[CLIENT]/history.md`
```

### 3.5 Client Data (3 min)

Copy from `client-data/[CLIENT].yaml`:

```yaml
client_name: "[From YAML]"
client_email: "[From YAML]"
fiscal_data:
  vat_id: "[From YAML]"
template_description: "[From YAML]"
```

### 3.6 Business Rules (4 min)

For each calculation/transformation:

```markdown
### Rule 1: [RULE_NAME]
**Description**: [What this rule does]
**Formula**: [If calculation]
**Example**:
- Input: 1,234.56 ÷ 100
- Output: 12 days
**Rationale**: [Why client requires this]
```

---

## Step 4: Create Test Cases (10 min)

```bash
# Create test file
mkdir -p tests/skills
touch tests/skills/[command-name]-tests.md
```

### Test Case Template

```markdown
# Test Cases: /[command-name]

## Test 1: Happy Path
**Input**: `path/to/sample_document.pdf`
**Expected Fields Extracted**:
- Order Number: "12345"
- Amount: 1,234.56
- Date: 2026-02-15

**Expected Calculation**:
- Days: 12 (from 1,234.56 ÷ 100)

**Expected Output**:
```
[Paste exact expected output]
```

**Validation Checklist**:
- [ ] Order number correct
- [ ] Calculation correct
- [ ] Format matches template

## Test 2: Edge Case - Missing Field
**Input**: Document with missing [FIELD_NAME]
**Expected Behavior**: Error message
**Expected Output**:
```
❌ ERROR: Cannot extract [FIELD_NAME]

Solution:
1. Verify document contains [FIELD_NAME]
2. Check document version matches template
3. Contact client if format changed
```

## Test 3: Edge Case - Boundary Value
**Input**: Amount at boundary (e.g., 99.99)
**Expected Output**: Correct handling of edge case
**Validation**: [Specific checks]
```

---

## Step 5: Test with Real Data (10 min)

### 5.1 Obtain Sample

- Ask client for sample document
- Or use anonymized past document
- Ensure represents typical case

### 5.2 Execute Workflow Manually

```
1. Read file at path
2. Extract fields (note values)
3. Apply calculations (show work)
4. Generate output
5. Compare with expected
```

### 5.3 Validate Each Phase

```
Phase 1 Validation: ✅ File found, format OK
Phase 2 Extraction:  ✅ All fields extracted
Phase 3 Calculation: ✅ Results match expected
Phase 4 Output:      ✅ Format matches template
Phase 5 Persistence: ✅ File saved correctly
```

### 5.4 Refine Based on Results

- Fix extraction if fields wrong
- Adjust calculations if results off
- Update template if format mismatch

---

## Step 6: Deploy (5 min)

### 6.1 Final Validation

```bash
# Run validation checklist
# See tools/validation-checklist.md

- [ ] All placeholders replaced
- [ ] Client data embedded
- [ ] All test cases pass
- [ ] Error handling works
- [ ] Output format correct
```

### 6.2 Add to CLAUDE.md

```markdown
# In ~/.claude/CLAUDE.md

## Slash Commands

### Client-Specific Skills

#### /[command-name]

**Usage**: `/[command-name] "[INPUT]"`

**Purpose**: [ONE-LINE DESCRIPTION]

**Trigger keywords**: "[keyword1]", "[keyword2]", "[CLIENT_NAME]"

**Example**:
```
/[command-name] "path/to/file.pdf"
```

**Time savings**: X min per execution

**Client**: [CLIENT_NAME]
```

### 6.3 Create History File

```bash
mkdir -p client-data/[CLIENT]
touch client-data/[CLIENT]/history.md
```

```markdown
# /[command-name] - Execution History

## 2026-02-26
- File: order_12345.pdf
- Result: Success
- Output: invoice_2026-02-26.pdf
- Notes: First production use

## [Next execution...]
```

---

## Step 7: First Production Use (5 min)

### Execute Command

```
User: "[trigger keyword]"
Assistant: "Uso /[command-name] per automatizzare"
User: /[command-name] "path/to/real_file.pdf"
```

### Monitor Output

1. Verify each phase executes
2. Check output correctness
3. Ask user to confirm accuracy
4. Log in history file

### Document Issues

If any errors:
```markdown
## Issue Log

### 2026-02-26: [Issue Title]
**Severity**: [High/Medium/Low]
**Description**: [What went wrong]
**Fix Applied**: [How it was resolved]
**Version**: Incremented to 1.0.1
```

---

## Success Checklist

Your skill is production-ready if:

- [ ] All template sections filled
- [ ] Client data fully embedded
- [ ] 3+ test cases documented and passing
- [ ] Tested with real client document
- [ ] Error messages clear and actionable
- [ ] Output matches client requirements exactly
- [ ] Added to `~/.claude/CLAUDE.md`
- [ ] History file created
- [ ] First production use successful
- [ ] User confirmed output correct

---

## What's Next?

### After First Month

- Review history file
- Calculate actual time savings
- Identify improvement opportunities
- Update version if needed

### If Client Changes Requirements

See `guides/maintenance-guide.md` → "Client Data Changes"

### To Create Similar Skill

Reuse this skill as template:
1. Copy `.claude/commands/[this-command].md`
2. Modify client data section
3. Adjust business rules
4. New command name
5. Test and deploy

---

## Time Breakdown

- Step 1 (Gather): 10 min
- Step 2 (Setup): 2 min
- Step 3 (Fill): 20 min
- Step 4 (Tests): 10 min
- Step 5 (Test Real): 10 min
- Step 6 (Deploy): 5 min
- Step 7 (Production): 5 min

**Total**: ~60 min (first skill)
**Subsequent**: ~30 min (reuse pattern)

---

## Troubleshooting

**"Client data incomplete"**
→ Mark with TODO, use dummy values, refine later

**"Extraction fails"**
→ Check file format, try different sample, adjust extraction logic

**"Calculation wrong"**
→ Verify formula, check rounding rules, test boundary cases

**"Output format mismatch"**
→ Compare with client template, adjust template section

---

**Guide Version**: 1.0.0
**For Template**: `client-specific-skill.md`
**Difficulty**: Beginner
**Last Updated**: 2026-02-26
