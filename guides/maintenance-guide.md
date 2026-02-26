# Maintenance Guide - Updating Existing Skills

> **Purpose**: How to update, fix, and evolve skills after deployment

---

## 🔄 When to Update

### Client-Specific Skills

**Update triggers**:
- ✅ Client changes document format
- ✅ New calculation rules added
- ✅ Client contact information changes
- ✅ Error discovered in production
- ✅ Performance improvement possible

**Frequency**: As needed (event-driven)

### Generic Frameworks

**Update triggers**:
- ✅ Principle violation discovered
- ✅ New edge case found
- ✅ Workflow optimization identified
- ✅ Conflict with other framework
- ✅ Better approach discovered

**Frequency**: Quarterly review + as-needed fixes

### Utility Commands

**Update triggers**:
- ✅ Tool/dependency updated
- ✅ New use case discovered
- ✅ Performance bottleneck
- ✅ Error in production

**Frequency**: As needed

---

## 📋 Update Process (Standard)

### Step 1: Document Issue (5 min)

Create issue log:

```markdown
# Issue Log: /[skill-name]

## [DATE]: [ISSUE-TITLE]

**Severity**: Critical|High|Medium|Low

**Description**:
[What went wrong or what needs improvement]

**Impact**:
- Users affected: [Number/percentage]
- Frequency: [How often this occurs]
- Workaround: [If any exists]

**Root Cause**:
[Why this happened]

**Proposed Fix**:
[How to address this]

**Testing Required**:
- [ ] [Test case 1]
- [ ] [Test case 2]
```

**Location**: `docs/skills/[skill-name]-issues.md`

---

### Step 2: Update Skill File (15-30 min)

#### 2.1 Increment Version

```yaml
# In skill file metadata
version: 1.0.0 → 1.0.1  # Bugfix
version: 1.0.0 → 1.1.0  # New feature
version: 1.0.0 → 2.0.0  # Breaking change
```

#### 2.2 Update Affected Sections

**Common updates**:

**Client data changed**:
```yaml
# Section 4: Client-Specific Data
client_email: "old@email.com" → "new@email.com"
```

**Business rule adjusted**:
```markdown
# Section 6: Business Rules

### Rule 1: Calculate Days
- Formula: Total ÷ Daily Rate
- Rounding: DOWN → UP  # CHANGED
- Example: 1234.56 ÷ 100 = 12.34 → 13 days  # UPDATED
```

**Error handling improved**:
```markdown
# Section 8: Error Handling

#### Error 3: NEW - Invalid Format Version
```
❌ ERROR: Document format not recognized

This appears to be format version 2.0.
Currently supported: v1.x only.

Solution:
1. Request v1.x format from client
2. Or update skill to support v2.0
```
```

#### 2.3 Document in Version History

```markdown
# At end of skill file

### Version History

```
v1.0.0 (2026-02-26): Initial release
v1.0.1 (2026-03-15): Fixed rounding bug in calculation
v1.1.0 (2026-04-20): Added support for format v2.0
```
```

---

### Step 3: Update Tests (10 min)

Add test for fixed issue:

```markdown
# In tests/skills/[skill-name]-tests.md

## Test 4: Regression Test - Issue #[DATE]

**Issue**: [Brief description of bug]

**Input**: [Input that triggered bug]

**Expected (after fix)**:
```
[Correct output]
```

**Validation**:
- [ ] Bug no longer occurs
- [ ] Edge case handled correctly
```

---

### Step 4: Test Updated Skill (15 min)

#### 4.1 Test Fix

Run test case that failed before:
- [ ] Test now passes
- [ ] Fix doesn't break other tests

#### 4.2 Regression Testing

Run all existing test cases:
- [ ] Test 1: Still passes
- [ ] Test 2: Still passes
- [ ] Test 3: Still passes
- [ ] Test N: Still passes

#### 4.3 Test in Production-Like Environment

If possible:
- [ ] Test with real client data
- [ ] Test with boundary cases
- [ ] Test error handling

---

### Step 5: Deploy Update (5 min)

#### 5.1 Update Documentation

If skill file is in `.claude/commands/`:
```bash
# File already updated in Step 2
# Verify changes saved
```

If full docs in `docs/`:
```bash
# Update both locations
cp .claude/commands/[skill-name].md docs/skills/[skill-name]-full.md
# Or update full docs separately if different
```

#### 5.2 Communicate Change

**If breaking change (v2.0)**:
- Notify users
- Document migration path
- Update examples

**If bugfix (v1.0.1)**:
- Note in history log
- Update SKILLS-INDEX if exists

---

### Step 6: Monitor (Ongoing)

After update:

```markdown
# In client-data/[CLIENT]/history.md or logs/

## 2026-03-15: Post-Update Monitoring

**Version deployed**: v1.0.1

**Executions monitored**: 10

**Results**:
- Success: 10/10
- Failures: 0/10
- Issue resolved: ✅

**Notes**: Fix working as expected
```

---

## 🛠️ Common Update Scenarios

### Scenario 1: Client Data Changed

**Example**: Client email changed

**Steps**:
1. Update section 4 (Client Data)
2. Increment version: 1.0.0 → 1.0.1
3. Test output includes new email
4. Update client-data YAML file
5. Deploy

**Time**: 10 minutes

---

### Scenario 2: Calculation Rule Adjusted

**Example**: Rounding direction changed

**Steps**:
1. Update section 6 (Business Rules)
2. Update examples with new calculation
3. Add regression test
4. Increment version: 1.0.0 → 1.1.0
5. Test thoroughly (affects output)
6. Deploy
7. Monitor closely first week

**Time**: 30 minutes

---

### Scenario 3: New Edge Case Discovered

**Example**: Skill fails on empty input

**Steps**:
1. Add error handling (section 8)
2. Add validation (section 3, Phase 1)
3. Add test case
4. Increment version: 1.0.0 → 1.0.1
5. Test error case
6. Deploy

**Time**: 20 minutes

---

### Scenario 4: Performance Optimization

**Example**: Skill takes too long

**Steps**:
1. Profile bottleneck
2. Optimize slow phase
3. Add performance note (section 11)
4. Increment version: 1.0.0 → 1.1.0
5. Test speed improvement
6. Test no regression (output still correct)
7. Deploy

**Time**: 45 minutes

---

### Scenario 5: Breaking Change

**Example**: Complete format change

**Steps**:
1. Consider creating new skill vs updating
2. If updating:
   - Document migration in README
   - Update all sections affected
   - Increment: 1.0.0 → 2.0.0
   - Create migration guide
   - Test extensively
   - Notify users before deploy
3. Deploy with notice period

**Time**: 2-3 hours

---

## 🔍 Debugging Failed Skills

### Step 1: Identify Failure Point

```markdown
## Debug Log

**Command executed**: /[skill-name] "[input]"

**Phase 1 (Validation)**: ✅ Pass
**Phase 2 (Extraction)**: ❌ FAIL
  - Error: [Error message]
  - Expected: [What should happen]
  - Actual: [What happened]

**Failure point**: Phase 2, step 3
```

### Step 2: Reproduce Locally

```bash
# Get failing input
# Execute workflow manually step-by-step
# Note where it breaks
```

### Step 3: Root Cause Analysis

Ask:
- Did input format change?
- Is validation too strict?
- Is extraction logic wrong?
- Is calculation formula correct?
- Is output template outdated?

### Step 4: Fix and Test

- Apply fix to failing phase
- Test with failing input → should now pass
- Test with previous working inputs → should still pass
- Test edge cases

---

## 📊 Health Metrics

### Track These Metrics

```markdown
# In docs/skills/[skill-name]-metrics.md

## Monthly Metrics

### February 2026

**Executions**: 25
**Success rate**: 96% (24/25)
**Failures**: 1
  - Cause: Client format change
  - Fixed: v1.0.1

**Time savings**: 250 min total (10 min × 25)

**Issues opened**: 1
**Issues resolved**: 1

**User feedback**: Positive
```

### Health Thresholds

**Healthy**:
- ✅ Success rate ≥95%
- ✅ Used ≥1x/month
- ✅ Time savings measurable
- ✅ No critical bugs open

**Needs attention**:
- ⚠️ Success rate 80-95%
- ⚠️ Used <1x/month
- ⚠️ Medium priority bugs open

**Critical**:
- ❌ Success rate <80%
- ❌ Not used in 3+ months
- ❌ Critical bugs open

---

## 🗑️ Deprecation Process

### When to Deprecate

- Skill not used in 6+ months
- Client contract ended
- Better alternative exists
- Maintenance cost too high

### Deprecation Steps

1. **Mark as deprecated** in metadata:
   ```yaml
   status: deprecated
   deprecated_date: 2026-06-01
   reason: "Client contract ended"
   replacement: "N/A"
   ```

2. **Move to archive**:
   ```bash
   mv .claude/commands/[skill-name].md .claude/commands/archived/
   ```

3. **Update SKILLS-INDEX**:
   ```markdown
   ## Deprecated Skills

   | Command | Reason | Date | Replacement |
   |---------|--------|------|-------------|
   | /old-skill | Contract ended | 2026-06-01 | N/A |
   ```

4. **Document in history**:
   ```markdown
   # Final entry in history file

   ## 2026-06-01: Deprecated
   Reason: Client contract ended
   Final version: v1.5.2
   Total executions: 347
   Total time saved: 3,470 minutes (~58 hours)
   ```

---

## ✅ Maintenance Checklist

### Weekly (if active skill)
- [ ] Check for new issues reported
- [ ] Monitor success rate
- [ ] Review execution logs

### Monthly
- [ ] Calculate metrics (success rate, usage, time savings)
- [ ] Review open issues
- [ ] Plan updates if needed
- [ ] Test with recent data

### Quarterly
- [ ] Full health check
- [ ] User feedback review
- [ ] Consider optimizations
- [ ] Update documentation
- [ ] Deprecation review

---

## 🆘 Emergency Fixes

### Critical Bug in Production

**If skill is causing errors**:

1. **Immediate** (5 min):
   - Document issue
   - Notify users to stop using
   - Create hotfix branch/version

2. **Fix** (15-30 min):
   - Apply minimal fix
   - Test thoroughly
   - Increment patch: x.x.x → x.x.(x+1)

3. **Deploy** (5 min):
   - Update skill file
   - Notify users fix is ready
   - Monitor closely

4. **Post-mortem** (later):
   - Document root cause
   - Add regression test
   - Improve validation to prevent recurrence

---

## 📚 References

- **Validation**: `tools/validation-checklist.md`
- **Testing**: `tests/skills/[skill-name]-tests.md`
- **Metrics**: `docs/skills/[skill-name]-metrics.md`
- **History**: `client-data/[CLIENT]/history.md`

---

**Guide Version**: 1.0.0
**Last Updated**: 2026-02-26
**Applies to**: All skill types
