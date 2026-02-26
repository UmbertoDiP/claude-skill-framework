# Skill Template: Utility Command

> **Purpose**: Template per creare comandi utility di supporto (git, build, deploy, validation)

---

## 📋 Metadata Header

```markdown
---
description: [ONE-LINE DESCRIPTION OF UTILITY PURPOSE]
category: [utility|automation|helper]
complexity: [simple|moderate]
version: 1.0.0
created: [YYYY-MM-DD]
---
```

---

## 1. Command Summary

**Name**: `/[command-name]`

**Purpose**: [2-3 sentence description of what this utility does]

**When to use**:
- [Scenario 1: recurring operation]
- [Scenario 2: validation task]
- [Scenario 3: helper for workflow]

**Trigger context** (suggest when user mentions):
- "[keyword1]"
- "[keyword2]"
- "[operation-type]"

---

## 2. Usage

**Syntax**:
```
/[command-name] [REQUIRED_PARAM] [OPTIONAL_PARAM]
```

**Examples**:
```
/[command-name] param1
/[command-name] param1 --option
/[command-name] --help
```

**Parameters**:
- `REQUIRED_PARAM` (required): [Description, format expected]
- `OPTIONAL_PARAM` (optional): [Description, default value]
- `--option` (flag): [What this flag does]

---

## 3. What It Does

### Phase 1: Input Validation
- Check parameters format
- Verify prerequisites (tools, files, permissions)
- **If invalid**: Error message + usage instructions

### Phase 2: Execution
- [Main operation description]
- [What gets processed/analyzed/modified]
- [Side effects if any]

### Phase 3: Output
- Display results (success/fail + summary)
- Save output (if applicable)
- Exit with appropriate code

---

## 4. Output Format

### Console Output

```
✅ [COMMAND-NAME] - [OPERATION] Completed

📊 Summary:
  - [Metric 1]: [Value]
  - [Metric 2]: [Value]
  - [Metric 3]: [Value]

📝 Details:
  [Detailed information if needed]

✅ Status: [SUCCESS/WARNING/FAILED]
```

### File Output (if applicable)

- **Format**: [Text|JSON|Markdown]
- **Location**: `[output-directory]/[filename]`
- **Naming**: `[prefix]_[date]_[id].[ext]`

---

## 5. Error Handling

### Common Errors

#### Error 1: Missing Prerequisite
```
❌ ERROR: [Tool/File] not found

Solution:
1. Install [tool]: [install command]
2. Verify path: [verification command]
3. Retry command
```

#### Error 2: Invalid Parameter
```
❌ ERROR: Invalid [parameter-name]

Expected: [format]
Received: [value]

Usage: /[command-name] [correct-format]
```

#### Error 3: Operation Failed
```
❌ ERROR: [Operation] failed

Cause: [Reason]

Solution:
1. [Fix step 1]
2. [Fix step 2]
```

---

## 6. Integration

### Typical Workflow

```
[Preceding action]
  ↓
/[command-name] [params]  ← This utility
  ↓
[Following action]
```

### Related Commands

- `/related-command-1` - [How they relate]
- `/related-command-2` - [When to use instead]

---

## 7. Examples

### Example 1: Basic Usage

```bash
# User scenario
User: "[trigger phrase]"

# Command execution
/[command-name] input-value

# Output
✅ [COMMAND-NAME] - Operation Completed

📊 Summary:
  - Processed: 15 items
  - Success: 14
  - Warnings: 1

✅ Status: SUCCESS
```

### Example 2: With Options

```bash
# Command with flags
/[command-name] input-value --verbose --dry-run

# Output (dry-run mode)
ℹ️  DRY RUN MODE - No changes will be made

📊 Preview:
  - Would process: 15 items
  - Estimated time: 2 min

[Detailed preview...]
```

### Example 3: Error Case

```bash
# Command with invalid input
/[command-name] invalid-input

# Output
❌ ERROR: Invalid input format

Expected: [correct-format]
Received: "invalid-input"

Usage: /[command-name] [correct-format]
Example: /[command-name] correct-example
```

---

## 8. Options and Flags

### Available Options

**`--verbose`**:
- Show detailed output
- Include debug information
- Useful for troubleshooting

**`--dry-run`**:
- Preview operation without executing
- Safe for testing
- Shows what would happen

**`--output [path]`**:
- Specify custom output location
- Default: `[default-path]`
- Creates directory if missing

**`--help`**:
- Display usage information
- Show all available options
- Exit without executing

---

## 9. Testing Checklist

Before deploying this utility:

- [ ] Test with valid input
- [ ] Test with invalid input (error handling)
- [ ] Test with missing prerequisites
- [ ] Test all flags/options
- [ ] Verify output format
- [ ] Check exit codes (0=success, 1=error)
- [ ] Test in different environments (if applicable)
- [ ] Verify no side effects

---

## 10. Performance

**Expected runtime**: [time estimate for typical use]

**Optimization considerations**:
- [Performance tip 1]
- [Performance tip 2]

**Resource usage**:
- Memory: [typical usage]
- Disk: [if creates files]
- Network: [if makes API calls]

---

## 11. Dependencies

### Required Tools

- **[Tool 1]**: [version] - [what it's used for]
- **[Tool 2]**: [version] - [what it's used for]

### Installation

```bash
# Install dependencies
[installation commands]

# Verify installation
[verification commands]
```

---

## 12. Implementation Template (Code Structure)

```markdown
# File: .claude/commands/[command-name].md

---
description: [DESCRIPTION]
category: utility
---

[Brief summary paragraph]

**Usage**: `/[command-name] [PARAMS]`

**What it does**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Parameters**:
- `PARAM1`: [Description]
- `PARAM2`: [Description]

**Output format**:
```
[OUTPUT_TEMPLATE]
```

**Common options**:
- `--verbose`: Detailed output
- `--dry-run`: Preview mode

Execute [OPERATION] with [PARAMETERS].
```

---

## 13. Maintenance

### Version History

```
v1.0.0 (YYYY-MM-DD): Initial release
v1.1.0 (YYYY-MM-DD): Added [FEATURE]
v1.2.0 (YYYY-MM-DD): Fixed [BUG]
```

### Update Triggers

Update this utility when:
- New use case discovered
- Performance can be improved
- Bug reported
- Tool/dependency updated

---

## 14. Related Resources

- **Documentation**: `docs/[command-name].md`
- **Tests**: `tests/[command-name]-tests.md`
- **Examples**: `examples/[command-name]/`

---

## 📌 Quick Start

To create a new utility command:

1. **Copy this template** to `.claude/commands/[new-command].md`
2. **Replace all placeholders** in `[BRACKETS]`
3. **Define parameters** (section 2)
4. **Map execution** (section 3)
5. **Define output** (section 4)
6. **Add error handling** (section 5)
7. **Test thoroughly** (section 9)
8. **Document in** `~/.claude/CLAUDE.md` utility commands section

---

## ✅ Template Validation Checklist

Before considering this utility complete:

- [ ] All `[PLACEHOLDERS]` replaced
- [ ] Parameters clearly defined (section 2)
- [ ] Execution phases documented (section 3)
- [ ] Output format specified (section 4)
- [ ] At least 3 error scenarios covered (section 5)
- [ ] At least 3 examples provided (section 7)
- [ ] All flags/options documented (section 8)
- [ ] Testing checklist completed (section 9)
- [ ] Dependencies listed (section 11)
- [ ] Implementation template ready (section 12)

---

**Template Version**: 1.0.0
**Last Updated**: 2026-02-26
**Type**: Utility Command Template
**Complexity**: Simple to Moderate
