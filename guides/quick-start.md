# Quick Start Guide - 15 Minutes to Your First Skill

> **Goal**: Create and deploy your first skill in 15 minutes

---

## 🎯 Choose Your Path

### Path A: Client Automation (10-15 min)
**Use when**: Recurring task for specific client (invoice, report, data extraction)

### Path B: Quick Utility (5-10 min)
**Use when**: Simple helper command (git operation, validation, format conversion)

---

## Path A: Client Automation Skill

### Step 1: Copy Template (30 sec)

```bash
cd /path/to/your-project
cp /path/to/Template/templates/client-specific-skill.md .claude/commands/invoice.md
```

### Step 2: Fill Critical Sections (8 min)

Open `.claude/commands/invoice.md` and search for `TODO`:

**1. Metadata** (1 min):
```yaml
description: "Generate invoice from [CLIENT] purchase order"
client: "[CLIENT_NAME]"
category: "automation"
```

**2. Usage** (1 min):
```markdown
**Usage**: `/invoice "path/to/file.pdf"`

**Example**:
/invoice "C:\Downloads\order_12345.pdf"
```

**3. Client Data** (3 min):
```yaml
client_name: "[FULL_LEGAL_NAME]"
client_email: "[email@client.com]"
template_description: "[Standard description text]"
```

**4. Business Rules** (3 min):
```markdown
### Rule 1: Calculate Days
- Formula: Total Amount ÷ Daily Rate
- Rounding: DOWN
- Example: 1,234.56 ÷ 100 = 12.34 → 12 days
```

### Step 3: Test (5 min)

1. Get sample document from client
2. Follow workflow manually:
   - Read PDF → Extract fields → Calculate → Generate output
3. Verify output matches client requirements

### Step 4: Deploy (1 min)

Add to `~/.claude/CLAUDE.md`:

```markdown
#### /invoice

**Usage**: `/invoice "path/to/pdf"`
**Purpose**: Generate invoice from [CLIENT] purchase order
**Time savings**: 10 min per execution
```

**Done!** ✅

---

## Path B: Quick Utility

### Step 1: Copy Template (30 sec)

```bash
cd /path/to/your-project
cp /path/to/Template/templates/utility-command.md .claude/commands/quickbuild.md
```

### Step 2: Fill Essential Sections (5 min)

**1. Metadata** (30 sec):
```yaml
description: "Quick build verification for [PROJECT_TYPE]"
category: "utility"
```

**2. Usage** (1 min):
```markdown
**Usage**: `/quickbuild [project-path]`

**Example**:
/quickbuild ./my-project
```

**3. What It Does** (2 min):
```markdown
### Phase 1: Validation
- Check if pom.xml or package.json exists
- Verify required tools (Maven, Node, etc.)

### Phase 2: Execution
- Run build command (mvn compile or npm build)
- Capture output

### Phase 3: Output
- Display success/fail
- Show build time
- List errors if any
```

**4. Output Format** (1 min):
```
✅ QUICKBUILD - Build Completed

📊 Summary:
  - Build time: 45 seconds
  - Warnings: 2
  - Errors: 0

✅ Status: SUCCESS
```

### Step 3: Test (3 min)

```bash
# Test on real project
cd /your/test/project
# Execute workflow manually
# Verify output format
```

### Step 4: Deploy (30 sec)

Add to `~/.claude/CLAUDE.md`:

```markdown
#### /quickbuild

**Usage**: `/quickbuild [project-path]`
**Purpose**: Quick build verification
**Time savings**: 5 min per execution
```

**Done!** ✅

---

## 🚦 What's Next?

### If You Want More Control

**For Client Automation**:
- Read `guides/step-by-step-client.md` (7 detailed steps)
- Study example: `examples/example-client-skill/`

**For Complex Framework**:
- Read `guides/step-by-step-framework.md` (10 detailed steps)
- Study example: `examples/example-framework/`

### If You Want to Refine

1. **Add error handling** (section 8 of template)
2. **Create test cases** (`tests/[command-name]-tests.md`)
3. **Add more examples** (section 9 of template)
4. **Document edge cases**

---

## ✅ Success Checklist

Your skill is ready if:

- [ ] All `[PLACEHOLDERS]` replaced with real values
- [ ] Tested with real input (success case)
- [ ] Tested with invalid input (error case)
- [ ] Output format is clear and useful
- [ ] Added to `~/.claude/CLAUDE.md`
- [ ] Can execute without errors

---

## 🆘 Troubleshooting

### "Too many placeholders!"
→ Focus on sections 1-4 only, skip optional sections

### "Don't have client data yet"
→ Use dummy data, mark with `TODO`, refine later

### "Command doesn't work"
→ Check `tools/validation-checklist.md`

### "Need help deciding template"
→ Re-read "Choose Your Path" above
→ Check `README.md` → "Quando Usare Cosa"

---

## 📚 Reference

- **Full Guide Client**: `guides/step-by-step-client.md`
- **Full Guide Framework**: `guides/step-by-step-framework.md`
- **Maintenance**: `guides/maintenance-guide.md`
- **Validation**: `tools/validation-checklist.md`

---

**Guide Version**: 1.0.0
**Time Required**: 5-15 minutes
**Difficulty**: Beginner
**Last Updated**: 2026-02-26
