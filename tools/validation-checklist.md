# Validation Checklist - Pre-Deployment

> **Use this checklist before deploying any skill to production**

---

## 📋 Universal Checklist (All Skills)

### Template Completion

- [ ] **All `[PLACEHOLDERS]` replaced** with actual values
- [ ] **No TODO markers** remaining in production file
- [ ] **Metadata complete** (description, category, version, date)
- [ ] **Command name** follows naming convention (lowercase, hyphens)

### Documentation

- [ ] **Usage section** has ≥2 examples with real paths
- [ ] **Parameters** all documented (type, required/optional, default)
- [ ] **Output format** clearly defined
- [ ] **Error messages** actionable (what to do, not just what failed)

### Testing

- [ ] **Happy path** tested with real data
- [ ] **Error cases** tested (≥2 invalid inputs)
- [ ] **Edge cases** identified and tested
- [ ] **Output** verified manually (correctness, format)

### Deployment

- [ ] **File saved** in correct location (`.claude/commands/`)
- [ ] **Added to** `~/.claude/CLAUDE.md` or project CLAUDE.md
- [ ] **History/log** file created (if applicable)
- [ ] **Test data** preserved for future regression testing

---

## 🔧 Client-Specific Skills

### Client Data

- [ ] **Client info** complete (name, code, email)
- [ ] **Fiscal data** verified (VAT, tax ID, codes)
- [ ] **Templates** finalized (no dummy text)
- [ ] **All constants embedded** (no user input needed for client data)

### Business Rules

- [ ] **≥2 business rules** documented
- [ ] **Each rule** has concrete example (input → output)
- [ ] **Calculations** manually verified (formula correct)
- [ ] **Rounding rules** explicit (UP/DOWN/NEAREST)

### Workflow Phases

- [ ] **Phase 1 (Validation)** handles all invalid inputs
- [ ] **Phase 2 (Extraction)** tested on real document
- [ ] **Phase 3 (Transformation)** calculations verified
- [ ] **Phase 4 (Output)** matches client requirements exactly
- [ ] **Phase 5 (Persistence)** logs/saves correctly (if applicable)

### Testing

- [ ] **Test Case 1**: Happy path with real client document
- [ ] **Test Case 2**: Edge case (boundary value, partial data)
- [ ] **Test Case 3**: Error case (missing field, invalid format)
- [ ] **Client confirmation**: Output approved by client (if possible)

---

## 🧠 Generic Frameworks

### Principles

- [ ] **3-5 core principles** defined
- [ ] **Each principle** has clear definition
- [ ] **Each principle** has rationale (why it exists)
- [ ] **Each principle** has concrete examples (✅ good, ❌ bad)
- [ ] **Principles independent** (not redundant)
- [ ] **Principles falsifiable** (can check if followed)

### Output Template

- [ ] **Standardized format** documented
- [ ] **All sections** defined (purpose, content, format)
- [ ] **Required vs optional** sections marked
- [ ] **Template complete** (no ambiguous sections)

### Workflow

- [ ] **≥3 phases** defined sequentially
- [ ] **Each phase** has clear inputs/outputs
- [ ] **Success criteria** measurable for each phase
- [ ] **Failure modes** documented
- [ ] **No circular dependencies** between phases

### Examples

- [ ] **Example 1**: Standard case, all phases executed
- [ ] **Example 2**: Edge case with incomplete information
- [ ] **Both examples** show complete output following template
- [ ] **Both examples** demonstrate all principles applied

### Validation

- [ ] **Tested retroactively** on ≥3 historical cases
- [ ] **≥60% cases** show measurable improvement
- [ ] **Trade-offs** documented (time, complexity)
- [ ] **Failure modes** identified from testing

### Activation

- [ ] **Explicit triggers** defined (commands, phrases)
- [ ] **Implicit triggers** defined (patterns, keywords)
- [ ] **Anti-patterns** documented (when NOT to use)
- [ ] **Confidence thresholds** set for auto-suggest

---

## 🛠️ Utility Commands

### Functionality

- [ ] **Single responsibility** (does one thing well)
- [ ] **Parameters simple** (≤3 required params)
- [ ] **Output clear** (success/fail immediately visible)
- [ ] **No side effects** (or explicitly documented)

### Error Handling

- [ ] **Missing prerequisites** caught and explained
- [ ] **Invalid parameters** caught with helpful error
- [ ] **Operation failures** provide actionable solution
- [ ] **Exit codes** correct (0=success, 1=error)

### Options/Flags

- [ ] **All flags** documented (what they do, examples)
- [ ] **`--help` flag** implemented (shows usage)
- [ ] **`--verbose` flag** considered (for debugging)
- [ ] **`--dry-run` flag** considered (for safety)

### Testing

- [ ] **Valid input** test passed
- [ ] **Invalid input** test passed (error handling)
- [ ] **All flags** tested individually
- [ ] **Flag combinations** tested (if applicable)

---

## ⚡ Performance Checks

### Execution Time

- [ ] **Typical runtime** documented
- [ ] **Timeout** considered (if long-running)
- [ ] **Progress indication** added (if >10 seconds)
- [ ] **Optimization** considered if slow

### Resource Usage

- [ ] **Memory usage** reasonable (no memory leaks)
- [ ] **Disk usage** documented (if creates files)
- [ ] **Network usage** documented (if makes API calls)
- [ ] **Cleanup** implemented (temp files removed)

---

## 🔒 Security Checks

### Input Validation

- [ ] **Path injection** prevented (if accepting file paths)
- [ ] **Command injection** prevented (if executing commands)
- [ ] **SQL injection** prevented (if database access)
- [ ] **XSS prevention** considered (if web output)

### Sensitive Data

- [ ] **No hardcoded secrets** (API keys, passwords)
- [ ] **No sensitive data logged** (credit cards, SSN, etc.)
- [ ] **Client data embedded** uses sanitized/authorized data only
- [ ] **File permissions** appropriate (if creating files)

---

## 📊 Quality Metrics

### Code Quality

- [ ] **No dead code** (unused sections removed)
- [ ] **No debug statements** left in production
- [ ] **Comments helpful** (not obvious or redundant)
- [ ] **Naming clear** (command name, parameter names)

### Documentation Quality

- [ ] **No typos** in user-facing text
- [ ] **Examples runnable** (paths exist or clearly marked as examples)
- [ ] **Error messages** grammatically correct
- [ ] **Formatting consistent** (markdown, indentation)

### Maintainability

- [ ] **Version number** set (1.0.0 for initial)
- [ ] **Created date** set
- [ ] **Version history** section added
- [ ] **Update triggers** documented (when to update)

---

## 🎯 Integration Checks

### With Existing Skills

- [ ] **No name conflicts** with existing commands
- [ ] **Complementary** to existing skills (or explicitly replaces)
- [ ] **Integration points** documented
- [ ] **Related commands** listed (if applicable)

### With Workflow

- [ ] **Fits into workflow** at clear phase
- [ ] **Prerequisites** documented (what comes before)
- [ ] **Next steps** documented (what comes after)
- [ ] **Typical flow** diagram/description provided

---

## 📝 Documentation Checks

### In Skill File

- [ ] **Usage section** complete and clear
- [ ] **Examples section** has ≥2 examples
- [ ] **Error handling section** covers common cases
- [ ] **Output format** shows exact structure

### In CLAUDE.md

- [ ] **Command listed** in appropriate section
- [ ] **One-line description** clear and concise
- [ ] **Trigger keywords** listed
- [ ] **Time savings** documented (if measurable)

### External Docs (if applicable)

- [ ] **Full documentation** in `docs/` (if complex skill)
- [ ] **Test cases** documented in `tests/`
- [ ] **Examples** provided in `examples/`
- [ ] **README** updated (if project-specific)

---

## ✅ Final Checks

### Pre-Deployment

- [ ] **All above sections** reviewed
- [ ] **No critical issues** outstanding
- [ ] **Backup** of old version (if updating existing skill)
- [ ] **Rollback plan** ready (if critical skill)

### Post-Deployment

- [ ] **Monitor first use** closely
- [ ] **User confirms** output correct
- [ ] **Log execution** in history file
- [ ] **Document issues** if any found

---

## 🎓 Skill Maturity Levels

### Level 1: MVP (Minimum Viable Product)
**Required**:
- All `[PLACEHOLDERS]` replaced
- Happy path tested once
- Basic error handling
- Added to CLAUDE.md

**Use for**: Internal testing, low-stakes automation

---

### Level 2: Production (Standard)
**Required**:
- All Universal Checklist items ✅
- All skill-type-specific items ✅
- ≥3 test cases passed
- Documentation complete

**Use for**: Regular production use, non-critical automation

---

### Level 3: Mission-Critical
**Required**:
- All Level 2 items ✅
- ≥5 test cases (including edge cases)
- Security review passed
- Performance validated
- Rollback plan documented
- User training completed (if multi-user)

**Use for**: Client-facing output, financial calculations, critical automation

---

## 🆘 If Checklist Fails

### Missing Items

**If <50% items checked**:
- Skill not ready for deployment
- Complete missing sections first
- Consider if skill is actually needed

**If 50-80% items checked**:
- Identify critical missing items
- Complete those first
- Document remaining items as "known issues"

**If >80% items checked**:
- Proceed with deployment
- Document remaining items as "future improvements"
- Plan update for next version

### Critical Failures

**If any security issue**:
- ❌ DO NOT DEPLOY
- Fix immediately
- Re-test security checks

**If client data incorrect**:
- ❌ DO NOT DEPLOY for that client
- Verify data with client
- Update and re-validate

**If calculations wrong**:
- ❌ DO NOT DEPLOY
- Fix formula
- Test extensively (≥5 cases)
- Have someone else verify

---

## 📞 Support

For clarification on any checklist item:
- Check relevant guide in `guides/`
- Study examples in `examples/`
- Review template in `templates/`

---

**Checklist Version**: 1.0.0
**Last Updated**: 2026-02-26
**Applies to**: All skill types
