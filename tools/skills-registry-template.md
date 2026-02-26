# Skills Registry Template

> **Central registry** to track all skills in your project

**Copy this file to**: `docs/SKILLS-REGISTRY.md` in your project

---

## 📚 Client-Specific Skills

| Command | Client | Purpose | Created | Last Updated | Status |
|---------|--------|---------|---------|--------------|--------|
| `/[command-name]` | [CLIENT] | [Purpose] | YYYY-MM-DD | YYYY-MM-DD | ✅ Active |
| | | | | | |

**Location**: `.claude/commands/`

**Usage stats** (monthly):
- `/[command-1]`: XX executions, XX% success rate
- `/[command-2]`: XX executions, XX% success rate

---

## 🧠 Generic Frameworks

| Framework | Category | Purpose | Created | Last Updated | Status |
|-----------|----------|---------|---------|--------------|--------|
| `[framework-name]` | [Category] | [Purpose] | YYYY-MM-DD | YYYY-MM-DD | ✅ Active |
| | | | | | |

**Full Documentation**: `docs/[FRAMEWORK-NAME].md`

**Usage stats** (monthly):
- `[framework-1]`: XX applications, XX% effectiveness
- `[framework-2]`: XX applications, XX% effectiveness

---

## 🛠️ Utility Commands

| Command | Purpose | Created | Last Updated | Status |
|---------|---------|---------|--------------|--------|
| `/[command-name]` | [Purpose] | YYYY-MM-DD | YYYY-MM-DD | ✅ Active |
| | | | | |

**Usage stats** (monthly):
- `/[utility-1]`: XX executions
- `/[utility-2]`: XX executions

---

## 🏗️ In Development

| Name | Type | Purpose | Target Date | Progress |
|------|------|---------|-------------|----------|
| `[skill-name]` | [Type] | [Purpose] | YYYY-MM-DD | XX% |
| | | | | |

---

## 🗂️ Deprecated Skills

| Command | Type | Deprecated Date | Reason | Replacement |
|---------|------|-----------------|--------|-------------|
| `/[old-command]` | [Type] | YYYY-MM-DD | [Reason] | [New command or N/A] |
| | | | | |

**Archive Location**: `.claude/commands/archived/`

---

## 📊 Overall Statistics

### By Type
- **Client-Specific**: X active skills
- **Generic Frameworks**: X active frameworks
- **Utility Commands**: X active utilities
- **Total**: XX active skills

### By Status
- ✅ **Active**: XX
- 🏗️ **In Development**: X
- ⚠️ **Needs Update**: X
- 🗂️ **Deprecated**: X

### Health Metrics
- **Average success rate**: XX%
- **Total executions (month)**: XXX
- **Total time saved (month)**: XXX minutes

---

## 🎯 Skills by Use Case

### Document Processing
- `/[command-1]` - [Description]
- `/[command-2]` - [Description]

### Development Workflow
- `/[command-3]` - [Description]
- `[framework-1]` - [Description]

### Quality Assurance
- `[framework-2]` - [Description]
- `/[command-4]` - [Description]

### Reporting
- `/[command-5]` - [Description]

---

## 🔗 Integration Map

```
[Workflow Name]
  ↓
/[command-1] [params]          ← [Description]
  ↓
[framework-1] (implicit)       ← [Description]
  ↓
/[command-2] [params]          ← [Description]
  ↓
[next-action]
```

---

## 📖 Learning Path

### For New Users

**Week 1: Basics**
1. Read README.md
2. Execute: `/[command-1]`, `/[command-2]`
3. Understand trigger keywords

**Week 2: Client-Specific**
1. Study `/[command-1]` implementation
2. Create test skill using template
3. Run on sample data

**Week 3: Frameworks**
1. Study `[framework-1]` documentation
2. Apply to real problem
3. Understand principles

**Week 4: Creation**
1. Identify need for new skill
2. Choose template (client vs framework)
3. Create and test new skill

---

## 🤝 Contributing

### Proposing New Skill

1. **Check** if similar skill exists (search this registry)
2. **Validate** reusability (≥3 times/month)
3. **Choose template** from `/path/to/Template/templates/`
4. **Create** following guide in `/path/to/Template/guides/`
5. **Test** complete checklist in `/path/to/Template/tools/validation-checklist.md`
6. **Document** add to this registry
7. **Review** test with another user (if multi-user project)

### Reporting Issues

```markdown
# Issue: /[command-name]

**Date**: YYYY-MM-DD
**Severity**: [Critical|High|Medium|Low]
**Execution**: [What you ran]
**Expected**: [What should happen]
**Actual**: [What happened]
**Input**: [Sample data if applicable]
**Error**: [Error message if any]
```

**Submit to**: `docs/skills/issues/YYYY-MM.md`

---

## 📞 Support

- **Quick Start**: `/path/to/Template/guides/quick-start.md`
- **Client Skills**: `/path/to/Template/guides/step-by-step-client.md`
- **Frameworks**: `/path/to/Template/guides/step-by-step-framework.md`
- **Maintenance**: `/path/to/Template/guides/maintenance-guide.md`
- **Validation**: `/path/to/Template/tools/validation-checklist.md`

---

## 🔄 Maintenance Schedule

### Weekly (if project active)
- [ ] Check for new issues reported
- [ ] Monitor success rates
- [ ] Review execution logs

### Monthly
- [ ] Update usage statistics (tables above)
- [ ] Calculate time savings
- [ ] Review open issues
- [ ] Plan updates if needed

### Quarterly
- [ ] Full health check all skills
- [ ] User feedback review
- [ ] Consider deprecations (unused >3 months)
- [ ] Update documentation
- [ ] Archive old issues

---

## 🗂️ File Structure

```
your-project/
│
├── .claude/
│   └── commands/               ← Active skill files
│       ├── [command-1].md
│       ├── [command-2].md
│       ├── [framework-1].md
│       └── archived/           ← Deprecated skills
│
├── docs/
│   ├── SKILLS-REGISTRY.md      ← This file
│   └── skills/                 ← Full documentation
│       ├── [command-1]-full.md
│       ├── [framework-1]-full.md
│       └── issues/             ← Issue tracking
│
├── client-data/                ← Client information
│   ├── [CLIENT1].yaml
│   └── [CLIENT2].yaml
│
└── tests/
    └── skills/                 ← Test cases
        ├── [command-1]-tests.md
        └── [framework-1]-tests.md
```

---

## 📝 Notes

### Conventions

**Naming**:
- Client commands: lowercase with hyphens (`/invoice`, `/report-monthly`)
- Frameworks: lowercase with hyphens (`taskgemini`, `bug-analysis`)
- Utilities: lowercase with hyphens (`/quick-build`, `/git-analyze`)

**Versioning**:
- `x.0.0`: Breaking changes
- `x.y.0`: New features (backwards compatible)
- `x.y.z`: Bugfixes only

**Status codes**:
- ✅ Active: In production, working as expected
- 🏗️ In Development: Being created/tested
- ⚠️ Needs Update: Known issues, still usable
- ❌ Broken: Not working, do not use
- 🗂️ Deprecated: Replaced or no longer needed

---

## ✅ Registry Health

This registry is **healthy** if:
- [ ] Updated monthly (statistics, new skills)
- [ ] All active skills have status ✅
- [ ] No critical issues open >1 week
- [ ] Usage stats show skills are actually used
- [ ] Deprecated skills properly archived

This registry is **unhealthy** if:
- [ ] Not updated in >3 months
- [ ] Multiple skills marked ❌
- [ ] Critical issues ignored
- [ ] Many skills with 0 executions
- [ ] Deprecated skills still in main directory

---

**Registry Template Version**: 1.0.0
**Last Updated**: YYYY-MM-DD
**Maintained By**: [Your Name or Team]
**Next Review**: YYYY-MM-DD
