# Skill Template: Client-Specific Command

> **Purpose**: Template per creare comandi slash specifici per un cliente (es. /fattura per Experis, /timesheet per reporting)

---

## 📋 Metadata Header

```markdown
---
description: [ONE-LINE DESCRIPTION OF WHAT THIS COMMAND DOES]
client: [CLIENT_NAME]
category: [automation|reporting|integration|data-extraction]
version: 1.0.0
created: [YYYY-MM-DD]
---
```

---

## 1. Command Summary

**Name**: `/[command-name]`

**Purpose**: [2-3 sentence description of what this command accomplishes for the client]

**When to use**:
- [Scenario 1: when client needs X]
- [Scenario 2: recurring task Y]
- [Scenario 3: data extraction from Z]

**Trigger keywords** (auto-suggest this command when user mentions):
- "[keyword1]"
- "[keyword2]"
- "[client-specific term]"
- "[document type]"

---

## 2. Usage

**Syntax**:
```
/[command-name] "[PATH_OR_INPUT]" [OPTIONS]
```

**Examples**:
```
/[command-name] "C:\Path\To\Document.pdf"
/[command-name] "input-data" --option1 --option2
/[command-name] --interactive
```

**Parameters**:
- `PATH_OR_INPUT` (required): [Description of main input]
- `--option1` (optional): [Description of option1, default value]
- `--option2` (optional): [Description of option2, default value]

---

## 3. What It Does (Step-by-Step)

### Phase 1: Input Validation
- Verify file exists (if file-based)
- Validate format (PDF, Excel, JSON, etc.)
- Check prerequisites (API keys, config files, etc.)
- **If validation fails**: Error message + instructions

### Phase 2: Data Extraction
- Read input document/data
- Extract key fields:
  - Field 1: [description]
  - Field 2: [description]
  - Field 3: [description]
- Apply client-specific parsing rules (see section 6)

### Phase 3: Data Transformation
- Calculate derived fields (if any)
- Apply business logic:
  - Rule 1: [description]
  - Rule 2: [description]
- Validate consistency (cross-field checks)

### Phase 4: Output Generation
- Generate output in client-required format
- Apply template (see section 5)
- Save to designated location (optional)
- Display summary to user

### Phase 5: Persistence (Optional)
- Update history file: `materiale-extra/[CLIENT]/history.md`
- Log execution: `materiale-extra/[CLIENT]/logs/[DATE].log`
- Backup original input (if destructive operation)

---

## 4. Client-Specific Data

> **CRITICAL**: These constants MUST be embedded in the skill, never ask user for them

### 4.1 Client Information
```yaml
client_name: "[FULL_LEGAL_NAME]"
client_code: "[SHORT_CODE]"
fiscal_id: "[VAT_OR_TAX_ID]"
sdi_code: "[ELECTRONIC_INVOICE_CODE]"  # If applicable (Italy)
email: "[CONTACT_EMAIL]"
```

### 4.2 Templates
```yaml
output_template: |
  [FIELD_1]: [VALUE_1]
  [FIELD_2]: [VALUE_2]
  [FIELD_3]: [VALUE_3]

email_template: |
  To: [CLIENT_EMAIL]
  Subject: [SUBJECT_TEMPLATE]
  Body: |
    [EMAIL_BODY_TEMPLATE]
```

### 4.3 Calculation Rules
```yaml
calculation_1:
  formula: "[FORMULA_DESCRIPTION]"
  rounding: "[UP|DOWN|NEAREST]"
  decimals: [N]

calculation_2:
  formula: "[FORMULA_DESCRIPTION]"
  conditions:
    - if: "[CONDITION]"
      then: "[RESULT]"
```

---

## 5. Output Format

### 5.1 Console Output
```
✅ [COMMAND-NAME] - [CLIENT] - [ACTION_COMPLETED]

📋 Extracted Data:
  - Field 1: [VALUE]
  - Field 2: [VALUE]
  - Field 3: [VALUE]

📧 Output Generated:
  [OUTPUT_PREVIEW]

📁 Saved to: [PATH_TO_OUTPUT]

✅ Checklist:
  - [ ] Field 1 validated
  - [ ] Field 2 calculated correctly
  - [ ] Output format correct
  - [ ] Email template ready
```

### 5.2 File Output (if applicable)
- **Format**: [PDF|Excel|JSON|Markdown]
- **Location**: `materiale-extra/[CLIENT]/output/[FILENAME]`
- **Naming convention**: `[PREFIX]_[DATE]_[ID].[ext]`

---

## 6. Important Rules (Client-Specific Logic)

### Rule 1: [RULE_NAME]
- **Description**: [What this rule does]
- **When**: [When this rule applies]
- **Formula**: [If calculation-based]
- **Example**:
  - Input: [EXAMPLE_INPUT]
  - Output: [EXAMPLE_OUTPUT]

### Rule 2: [RULE_NAME]
- **Description**: [What this rule does]
- **Exception**: [Edge case handling]
- **Rationale**: [Why client requires this]

### Rule 3: [RULE_NAME]
- **Critical**: [Yes/No]
- **Validation**: [How to verify this rule is followed]

---

## 7. Integration with Workflow

### Typical User Flow
```
1. User receives [DOCUMENT_TYPE] from client
2. User mentions "[TRIGGER_KEYWORD]"
3. Claude suggests: "/[command-name]"
4. User executes command with path
5. Claude generates output + checklist
6. User verifies output
7. User sends to client (if email template provided)
```

### Integration Points
- **Before**: [What should be done before running this command]
- **After**: [What typically follows this command]
- **Related commands**: [`/command1`, `/command2`]

---

## 8. Error Handling

### Common Errors

#### Error 1: File Not Found
```
❌ ERROR: Cannot find file at [PATH]

Solution:
1. Verify path is correct
2. Check file exists in Downloads
3. Use absolute path (C:\...)
```

#### Error 2: Invalid Format
```
❌ ERROR: File format not recognized

Solution:
1. Verify file is [EXPECTED_FORMAT]
2. Check file is not corrupted
3. Re-download from client if needed
```

#### Error 3: Missing Required Field
```
❌ ERROR: Cannot extract [FIELD_NAME]

Solution:
1. Verify document contains [FIELD_NAME]
2. Check document matches client template version
3. Manual extraction may be required
```

---

## 9. Examples

### Example 1: Basic Usage
```
User: "Ho ricevuto il [DOCUMENT_TYPE] da [CLIENT]"
Assistant: "Uso /[command-name] per processare automaticamente"

Command: /[command-name] "C:\Users\umber\Downloads\doc.pdf"

Output:
✅ [COMMAND-NAME] - [CLIENT] - Completed

[...output details...]
```

### Example 2: With Options
```
Command: /[command-name] "input-data" --option1 --dry-run

Output:
ℹ️  DRY RUN MODE - No files will be saved

[...preview output...]
```

---

## 10. Testing Checklist

Before deploying this skill:

- [ ] Test with real client document
- [ ] Verify all fields extracted correctly
- [ ] Check calculations match expected results
- [ ] Validate output format matches client requirements
- [ ] Test error handling (missing file, invalid format)
- [ ] Verify email template renders correctly
- [ ] Check history file updates properly
- [ ] Test with edge cases (empty fields, special characters)

---

## 11. Maintenance

### Version History
```
v1.0.0 (YYYY-MM-DD): Initial release
v1.1.0 (YYYY-MM-DD): Added [FEATURE]
v1.2.0 (YYYY-MM-DD): Fixed [BUG]
```

### Update Triggers
Update this skill when:
- Client changes template format
- New calculation rules required
- Client contact information changes
- New output format requested

### Deprecation Plan
If client contract ends:
1. Mark skill as `[DEPRECATED]` in description
2. Move to `.claude/commands/archived/`
3. Document in `materiale-extra/[CLIENT]/README.md`

---

## 12. Implementation Template (Code Structure)

```markdown
# File: .claude/commands/[command-name].md

---
description: [DESCRIPTION]
client: [CLIENT]
---

[Brief summary paragraph]

**Usage**: `/[command-name] "[INPUT]"`

**What it does**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Client data embedded**:
- [DATA_1]: [VALUE_1]
- [DATA_2]: [VALUE_2]

**Output format**:
```
[OUTPUT_TEMPLATE]
```

**Important rules**:
- **Rule 1**: [DESCRIPTION]
- **Rule 2**: [DESCRIPTION]

Execute [OPERATION] with client-specific logic.
```

---

## 13. Related Resources

- **Client folder**: `materiale-extra/[CLIENT]/`
- **History file**: `materiale-extra/[CLIENT]/history.md`
- **Scripts** (if any): `materiale-extra/scripts/[command-name].ps1`
- **Templates**: `materiale-extra/[CLIENT]/templates/`

---

## 📌 Quick Start

To create a new client-specific skill:

1. **Copy this template** to `.claude/commands/[new-command].md`
2. **Replace all placeholders** in `[BRACKETS]`
3. **Fill section 4** with actual client data
4. **Define section 6** business rules precisely
5. **Test with real data** (section 10 checklist)
6. **Document in** `~/.claude/CLAUDE.md` slash commands section
7. **Update** `materiale-extra/docs/SKILLS-INDEX.md`

---

## ✅ Template Validation Checklist

Before considering this skill complete:

- [ ] All `[PLACEHOLDERS]` replaced with actual values
- [ ] Client data section (4) fully populated
- [ ] Business rules section (6) has at least 2 rules
- [ ] Output format section (5) shows exact template
- [ ] Error handling section (8) covers common cases
- [ ] At least 2 examples in section 9
- [ ] Testing checklist (10) completed with real data
- [ ] Command added to `~/.claude/CLAUDE.md`
- [ ] Command file created in `.claude/commands/`

---

**Template Version**: 1.0.0
**Last Updated**: 2026-02-26
**Based on**: `/fattura` (Experis), `/timesheet` (Experis), `/ticket` (Aruba)
