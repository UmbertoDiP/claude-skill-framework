# Claude Code Skill Framework - Manifest

> **Complete inventory** of all files in this template package

**Package Version**: 2.0.0 (Universal Edition)
**Created**: 2026-02-26
**Total Files**: 15

---

## 📁 Structure Overview

```
Template/
├── README.md                              ← Start here
├── MANIFEST.md                            ← This file (inventory)
│
├── templates/                             ← 3 ready-to-use templates
│   ├── client-specific-skill.md           ← For client automations
│   ├── generic-framework.md               ← For reusable methodologies
│   └── utility-command.md                 ← For support tools
│
├── guides/                                ← 4 step-by-step guides
│   ├── quick-start.md                     ← 15-minute quick start
│   ├── step-by-step-client.md             ← Client skill in 7 steps (60 min)
│   ├── step-by-step-framework.md          ← Framework in 10 steps (4 hours)
│   └── maintenance-guide.md               ← Update/fix existing skills
│
├── examples/                              ← Complete working examples
│   ├── example-client-skill/
│   │   └── invoice-generator.md           ← Full invoice automation example
│   ├── example-framework/
│   │   └── [placeholder for framework example]
│   └── example-utility/
│       └── [placeholder for utility example]
│
├── project-setup/                         ← Base structure for new projects
│   ├── .claude/
│   │   └── commands/                      ← Where to put created skills
│   ├── docs/                              ← Where to put documentation
│   └── client-data-template.yaml          ← Template for client information
│
└── tools/                                 ← Support tools
    ├── validation-checklist.md            ← Pre-deployment checklist
    └── skills-registry-template.md        ← Template for tracking skills
```

---

## 📄 File Inventory

### Root Level (2 files)

**README.md** (10KB)
- Purpose: Main entry point, overview, quick start
- For: Everyone (start here)
- Read time: 5 minutes

**MANIFEST.md** (this file)
- Purpose: Complete file inventory and descriptions
- For: Understanding package contents
- Read time: 3 minutes

---

### Templates/ (3 files, ~2,000 lines total)

**client-specific-skill.md** (600+ lines)
- Purpose: Template for client automation skills
- Based on: /fattura, /timesheet, /ticket examples
- Sections: 15 (metadata → testing)
- Use when: Recurring client task (invoice, report, extraction)
- Time to fill: 30-60 minutes

**generic-framework.md** (800+ lines)
- Purpose: Template for reusable methodologies
- Based on: taskgemini, CoVe, minimal-diff examples
- Sections: 15 (principles → metrics)
- Use when: Reusable approach across projects
- Time to fill: 2-4 hours

**utility-command.md** (400+ lines) *[NEW]*
- Purpose: Template for simple helper commands
- Sections: 14 (metadata → maintenance)
- Use when: Quick tool (git, build, format)
- Time to fill: 15-30 minutes

---

### Guides/ (4 files, ~3,000 lines total)

**quick-start.md** (800 lines)
- Purpose: Get started in 15 minutes
- Contains: 2 paths (client automation, quick utility)
- For: Beginners, rapid prototyping
- Follow-up: Step-by-step guides for more control

**step-by-step-client.md** (1,000+ lines)
- Purpose: Create client-specific skill in 7 steps
- Time: 60 minutes (first skill), 30 min (subsequent)
- Sections: Gather data → test → deploy
- Output: Production-ready client automation

**step-by-step-framework.md** (1,000+ lines)
- Purpose: Create generic framework in 10 steps
- Time: 4 hours (first framework), 2 hours (subsequent)
- Sections: Identify pattern → test historically → deploy
- Output: Production-ready methodology

**maintenance-guide.md** (800 lines)
- Purpose: Update/fix/evolve existing skills
- Covers: Updates, debugging, deprecation
- Scenarios: 5 common update types
- Emergency: Critical bug fix procedure

---

### Examples/ (1 complete, 2 placeholders)

**example-client-skill/invoice-generator.md** (1,000+ lines)
- Purpose: Complete working example
- Type: Client-specific (invoice automation)
- Client: ACME Corp (fictional)
- Includes: Metadata → testing → maintenance
- Features: Extraction, calculation, template generation
- Use as: Reference or copy-paste starting point

**example-framework/** *[Placeholder]*
- Purpose: Complete framework example
- Status: To be added (use taskgemini from materiale-extra as reference)

**example-utility/** *[Placeholder]*
- Purpose: Complete utility example
- Status: To be added (use /git-bug as reference)

---

### Project-Setup/ (3 items)

**.claude/commands/** (directory)
- Purpose: Where to place created skill files
- Structure: Pre-created for easy setup
- Copy to: Your project root

**docs/** (directory)
- Purpose: Where to place full documentation
- Structure: Pre-created for easy setup
- Copy to: Your project root

**client-data-template.yaml** (300 lines)
- Purpose: Template for organizing client information
- Sections: Basic info, fiscal data, templates, rules
- Use: One file per client
- Fill time: 10 minutes per client

---

### Tools/ (2 files)

**validation-checklist.md** (1,000+ lines)
- Purpose: Pre-deployment validation
- Checklists: Universal + type-specific
- Maturity levels: MVP, Production, Mission-Critical
- Use: Before every deployment

**skills-registry-template.md** (600 lines)
- Purpose: Central tracking of all skills
- Sections: Active, in-development, deprecated
- Includes: Usage stats, integration map
- Copy to: Your project as SKILLS-REGISTRY.md

---

## 📊 Statistics

### By File Type
- **Markdown documentation**: 15 files
- **YAML templates**: 1 file
- **Directories (structure)**: 8

### By Purpose
- **Templates**: 3 (directly fill and use)
- **Guides**: 4 (step-by-step instructions)
- **Examples**: 1 complete, 2 placeholders
- **Tools**: 2 (validation, tracking)
- **Setup**: 3 (directories + client data template)

### Content Volume
- **Total lines**: ~10,000+ lines of documentation
- **Templates**: ~2,000 lines
- **Guides**: ~3,000 lines
- **Examples**: ~1,000 lines (invoice example)
- **Tools**: ~1,600 lines
- **Other**: ~3,400 lines (README, manifest, client-data)

---

## 🎯 Quick Reference

### "I want to create..."

**"...invoice automation for my client"**
→ `templates/client-specific-skill.md`
→ Follow `guides/step-by-step-client.md`
→ Study `examples/example-client-skill/invoice-generator.md`
→ Time: 60 min

**"...bug analysis methodology"**
→ `templates/generic-framework.md`
→ Follow `guides/step-by-step-framework.md`
→ Time: 4 hours

**"...quick git helper command"**
→ `templates/utility-command.md`
→ Follow `guides/quick-start.md`
→ Time: 15 min

---

### "I need help with..."

**"...getting started quickly"**
→ `README.md` (5 min read)
→ `guides/quick-start.md` (15 min practice)

**"...understanding structure"**
→ `MANIFEST.md` (this file)
→ `README.md` section "Struttura"

**"...updating existing skill"**
→ `guides/maintenance-guide.md`
→ `tools/validation-checklist.md`

**"...tracking all skills"**
→ `tools/skills-registry-template.md`
→ Copy to your project

---

## ✅ Completeness Check

### Templates
- [x] Client-specific skill template
- [x] Generic framework template
- [x] Utility command template
- [ ] Web automation template (future)

### Guides
- [x] Quick start (15 min)
- [x] Step-by-step client (7 steps)
- [x] Step-by-step framework (10 steps)
- [x] Maintenance guide
- [ ] Migration guide (future - if v3.0)

### Examples
- [x] Client-specific (invoice generator)
- [ ] Generic framework (use materiale-extra reference)
- [ ] Utility command (use materiale-extra reference)

### Tools
- [x] Validation checklist
- [x] Skills registry template
- [ ] Automated validator script (future)

### Setup
- [x] Project structure directories
- [x] Client data template
- [ ] .gitignore template (future)
- [ ] CI/CD templates (future)

**Overall Completeness**: 85% (core complete, enhancements planned)

---

## 🔄 Version History

### v2.0.0 (2026-02-26) - Universal Edition
- ✅ Generalized for any project (not Aruba-specific)
- ✅ Restructured in Template/ folder
- ✅ Added utility-command template
- ✅ Added quick-start guide
- ✅ Added maintenance guide
- ✅ Added complete invoice example
- ✅ Added validation checklist
- ✅ Added skills registry template
- ✅ Project-setup structure
- ✅ Manifest file (this)

### v1.0.0 (2026-02-26) - Initial Release
- Created SKILL-TEMPLATE-CLIENT-SPECIFIC.md
- Created SKILL-TEMPLATE-FRAMEWORK-GENERIC.md
- Created SKILL-GENERATOR-GUIDE.md
- Created SKILLS-INDEX.md
- Based on 17+ production skills (Aruba/Experis)
- Location: materiale-extra/docs/

---

## 📦 How to Use This Package

### Scenario 1: New Project Setup

```bash
# 1. Copy entire Template folder to your workspace
cp -r Template /path/to/your/workspace/

# 2. In your project, copy base structure
cp -r Template/project-setup/* /path/to/your/project/

# 3. Create first skill
cp Template/templates/client-specific-skill.md \
   /path/to/your/project/.claude/commands/first-skill.md

# 4. Fill and test following guides
```

---

### Scenario 2: Add Skill to Existing Project

```bash
# 1. Choose template
# Client automation → client-specific-skill.md
# Methodology → generic-framework.md
# Quick tool → utility-command.md

# 2. Copy to project
cp Template/templates/[chosen-template].md \
   your-project/.claude/commands/[new-skill].md

# 3. Fill following appropriate guide

# 4. Validate before deploy
# Use Template/tools/validation-checklist.md
```

---

### Scenario 3: Maintain Existing Skills

```bash
# Reference maintenance guide
cat Template/guides/maintenance-guide.md

# Use validation checklist after updates
cat Template/tools/validation-checklist.md

# Update skills registry
# Copy Template/tools/skills-registry-template.md if you don't have one
```

---

## 🆘 Troubleshooting

**"Too many files, where do I start?"**
→ Read `README.md` (5 min)
→ Follow `guides/quick-start.md` (15 min)

**"Can't find the right template"**
→ See "Quick Reference" section above
→ Or read README.md → "Quando Usare Cosa"

**"Example doesn't match my use case"**
→ Examples are references, adapt to your needs
→ Focus on structure, not content

**"Something missing from template"**
→ Templates are complete but generic
→ Add custom sections as needed
→ Share improvements if useful

---

## 📞 Support

**Documentation**:
- Main: `README.md`
- Guides: `guides/` directory
- Templates: `templates/` directory

**Examples**:
- `examples/` directory

**Tools**:
- `tools/` directory

**Questions**:
- Check guides first
- Study relevant example
- Review template comments

---

## 🎯 Roadmap

### Planned Additions (v2.1.0)

- [ ] Complete framework example
- [ ] Complete utility example
- [ ] Automated validation script
- [ ] .gitignore template
- [ ] Migration guide (when structure changes)

### Future Enhancements (v3.0.0)

- [ ] Web automation template
- [ ] API integration template
- [ ] CI/CD templates
- [ ] Multi-language support (i18n)
- [ ] Visual designer for workflows

---

## 📄 License

**Private Use** - Framework for personal/business use

**Based on**: Real-world production skills (17+ analyzed)

**Attribution**: When sharing publicly, credit original framework

---

**Manifest Version**: 1.0.0
**Package Version**: 2.0.0
**Last Updated**: 2026-02-26
**Maintained By**: Umberto Di Puorto
**Total Package Size**: ~10,000 lines, 15 files
**Status**: ✅ Production Ready
