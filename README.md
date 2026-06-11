# Claude Code Skill Framework - Universal Template

> **Production-ready framework per creare skill/comandi riutilizzabili per qualsiasi progetto**

**Version**: 2.0.0 (Universal Edition)
**Created**: 2026-02-26
**License**: Private Use

---

## 🎯 Overview

Framework completo per creare:
1. **Client-Specific Skills** - Automazioni per clienti specifici (fatture, report, integrazioni)
2. **Generic Frameworks** - Metodologie riutilizzabili (analisi bug, verifiche, code style)
3. **Utility Commands** - Tool di supporto (git, build, deploy)

**Tempo creazione**: 30-60 min (client-specific), 2-4 ore (framework)
**Risparmio vs from-scratch**: ~70%

---

## 📁 Struttura

```
Template/
│
├── README.md                           ← Questo file (start here)
│
├── templates/                          ← Template pronti all'uso
│   ├── client-specific-skill.md        ← Per automazioni cliente
│   ├── generic-framework.md            ← Per metodologie riutilizzabili
│   └── utility-command.md              ← Per tool di supporto
│
├── guides/                             ← Guide step-by-step
│   ├── quick-start.md                  ← Start in 15 minuti
│   ├── step-by-step-client.md          ← Creare skill cliente (7 step)
│   ├── step-by-step-framework.md       ← Creare framework (10 step)
│   └── maintenance-guide.md            ← Aggiornare skill esistenti
│
├── examples/                           ← Esempi completi funzionanti
│   ├── example-client-skill/           ← Esempio invoice generator
│   ├── example-framework/              ← Esempio bug analysis
│   └── example-utility/                ← Esempio git helper
│
├── project-setup/                      ← Struttura base per nuovo progetto
│   ├── .claude/commands/               ← Dove mettere skill create
│   ├── docs/                           ← Dove mettere documentazione
│   └── client-data-template.yaml       ← Template dati cliente
│
└── tools/                              ← Tool di supporto
    ├── validation-checklist.md         ← Checklist prima deploy
    └── skills-registry-template.md     ← Template registro skill
```

---

## 🚀 Quick Start (15 minuti)

### Scenario 1: Automatizzare task per cliente

```bash
# 1. Copia template
cp templates/client-specific-skill.md your-project/.claude/commands/your-command.md

# 2. Compila placeholders (segui TODO nel file)
# [CLIENT_NAME], [COMMAND_NAME], [INPUT_TYPE], etc.

# 3. Test
# Esegui manualmente seguendo workflow nel file

# 4. Deploy
# Aggiungi a ~/.claude/CLAUDE.md nella sezione slash commands
```

**Tempo**: 30-60 min totali

---

### Scenario 2: Creare metodologia riutilizzabile

```bash
# 1. Copia template
cp templates/generic-framework.md your-project/docs/framework-name.md

# 2. Definisci principi core (3-5 regole)
# 3. Mappa workflow (fasi sequenziali)
# 4. Crea esempi (almeno 2)
# 5. Test su casi storici

# 6. Deploy minimal version
cp your-project/docs/framework-name.md your-project/.claude/commands/framework.md
# (usa sezione "Minimal Implementation" del template)
```

**Tempo**: 2-4 ore totali

---

## 📚 Documentazione

### Per Iniziare
1. **Leggi questo README** (5 min)
2. **Scegli template** in base a need:
   - Client automation → `templates/client-specific-skill.md`
   - Reusable methodology → `templates/generic-framework.md`
   - Support tool → `templates/utility-command.md`
3. **Segui guide** corrispondente in `guides/`
4. **Studia esempio** in `examples/`

### Guide Dettagliate
- `guides/quick-start.md` - Start veloce 15 min
- `guides/step-by-step-client.md` - Client skill in 7 step
- `guides/step-by-step-framework.md` - Framework in 10 step
- `guides/maintenance-guide.md` - Aggiornamenti e fix

---

## 🎯 Quando Usare Cosa

### Client-Specific Skill
**Usa quando**:
- Task ricorrente per cliente specifico (≥3 volte/mese)
- Input standardizzato (PDF, Excel, API)
- Output template fisso
- Dati cliente embedded (P.IVA, email, etc.)

**Esempi**: Invoice generator, timesheet, report automation

---

### Generic Framework
**Usa quando**:
- Metodologia riutilizzabile multi-progetto
- Principi universali applicabili
- Output standardizzato
- Workflow sequenziale

**Esempi**: Bug analysis, verification protocol, code style guide

---

### Utility Command
**Usa quando**:
- Operazione ripetitiva (git, build, deploy)
- Input semplice (pochi parametri)
- Output chiaro (success/fail)

**Esempi**: Git analysis, build verification, deployment automation

---

## 🏗️ Setup Nuovo Progetto

### Metodo 1: Copia struttura base

```bash
# 1. Copia struttura progetto
cp -r project-setup/* /path/to/your-project/

# 2. Adatta .claude/CLAUDE.md (se esiste già)
# Aggiungi sezione "Slash Commands" se mancante

# 3. Crea primo skill
cp templates/client-specific-skill.md your-project/.claude/commands/first-skill.md

# 4. Compila e testa
```

---

### Metodo 2: Setup manuale

```bash
# 1. Crea struttura base
cd /path/to/your-project
mkdir -p .claude/commands docs/skills client-data

# 2. Copia template desiderato
cp /path/to/Template/templates/[template-name].md .claude/commands/

# 3. Segui guide in Template/guides/
```

---

## 📊 Metriche di Successo

### Skill è SUCCESS se:

**Client-Specific**:
- ✅ Usata ≥1 volta/mese
- ✅ Risparmio ≥10 min/esecuzione
- ✅ Success rate ≥95%
- ✅ Zero correzioni manuali

**Framework**:
- ✅ Applicato a ≥5 problemi diversi
- ✅ Outcome migliorato vs standard approach
- ✅ Adottato senza prompting
- ✅ Output consistente con quality criteria

**Utility**:
- ✅ Usato ≥2 volte/settimana
- ✅ Risparmio ≥5 min/esecuzione
- ✅ Zero errori in produzione

---

## 🔄 Maintenance

### Quando Aggiornare

**Client-Specific**:
- Cliente cambia formato template
- Nuove regole di calcolo
- Contatti/dati cliente aggiornati
- Errori in produzione

**Framework**:
- Principio violato scoperto
- Nuovo edge case trovato
- Workflow migliorato
- Conflict con altro framework

**Processo**: Vedi `guides/maintenance-guide.md`

---

## 🎓 Best Practices

### DO
✅ Testa con dati reali prima deploy
✅ Documenta OGNI business rule con esempio
✅ Crea checklist validazione
✅ Version history in metadata
✅ Esempi completi (non pseudocodice)

### DON'T
❌ Lasciare placeholder non sostituiti
❌ Assumere input sempre validi
❌ Skill senza error handling
❌ Documentazione incompleta
❌ Deploy senza test

---

## 📦 Cosa Includere nel Tuo Progetto

### Minimo (per skill singola)
```
your-project/
├── .claude/commands/
│   └── your-skill.md          ← Skill file
└── docs/
    └── your-skill-full.md     ← Full documentation (optional)
```

### Completo (per progetto enterprise)
```
your-project/
├── .claude/commands/          ← Tutti i comandi
│   ├── skill1.md
│   ├── skill2.md
│   └── framework1.md
│
├── docs/skills/               ← Full documentation
│   ├── SKILLS-INDEX.md        ← Registry centralizzato
│   ├── skill1-full.md
│   └── framework1-full.md
│
├── client-data/               ← Dati cliente embedded
│   ├── client1.yaml
│   └── client2.yaml
│
└── tests/skills/              ← Test cases
    ├── skill1-tests.md
    └── framework1-tests.md
```

---

## 🔗 Integrazione con Claude Code

### Aggiungere skill a CLAUDE.md

```markdown
# In ~/.claude/CLAUDE.md o your-project/.claude/CLAUDE.md

## Slash Commands (Custom Skills)

### Client-Specific Skills

#### /your-command

**Usage**: `/your-command "[INPUT]"`

**Purpose**: [ONE-LINE DESCRIPTION]

**Trigger keywords**: "[keyword1]", "[keyword2]", "[CLIENT_NAME]"

**Example**:
```
/your-command "path/to/file.pdf"
```

**Time savings**: X min per execution
```

---

## 🆘 Troubleshooting

### Template non funziona
1. Verifica tutti `[PLACEHOLDERS]` sostituiti
2. Check sezione "Client Data" popolata
3. Valida con checklist in `tools/validation-checklist.md`

### Skill fallisce in produzione
1. Leggi `guides/maintenance-guide.md`
2. Verifica input validation
3. Testa error handling
4. Update version + documenta fix

### Non so quale template usare
1. Leggi "Quando Usare Cosa" (sopra)
2. Studia esempi in `examples/`
3. Start con `guides/quick-start.md`

---

## 📞 Support

### Documentazione
- **Quick Start**: `guides/quick-start.md`
- **Step-by-Step**: `guides/step-by-step-[type].md`
- **Maintenance**: `guides/maintenance-guide.md`
- **Validation**: `tools/validation-checklist.md`

### Esempi Funzionanti
- **Client Skill**: `examples/example-client-skill/`
- **Framework**: `examples/example-framework/`
- **Utility**: `examples/example-utility/`

### Template
- **Client-Specific**: `templates/client-specific-skill.md`
- **Generic Framework**: `templates/generic-framework.md`
- **Utility**: `templates/utility-command.md`

---

## 🎯 Next Steps

1. **Choose your path**:
   - Need client automation? → `guides/step-by-step-client.md`
   - Need reusable methodology? → `guides/step-by-step-framework.md`
   - Need quick tool? → `guides/quick-start.md`

2. **Copy template** da `templates/`

3. **Follow guide** corrispondente

4. **Test** con dati reali

5. **Deploy** nel tuo progetto

---

## 📜 Version History

- **v2.0.0** (2026-02-26): Universal Edition
  - Generalizzato per qualsiasi progetto
  - Struttura ottimizzata
  - 3 template (client, framework, utility)
  - 4 guide dettagliate
  - 3 esempi completi

- **v1.0.0** (2026-02-26): Initial Release
  - 2 template (client, framework)
  - Generator guide
  - Skills index
  - Based on 17 production skills

---

## 📄 License

**Private Use** - Framework per uso personale/aziendale

**Based on**: Analisi di 17+ production skills (Aruba, Experis projects)

---

**Maintainer**: Umberto Di Puorto
**Framework Version**: 2.0.0 (Universal)
**Last Updated**: 2026-02-26
**Status**: ✅ Production Ready


## Audit Tecnico
- **Linguaggi:** HTML/CSS/JS o generico
- **Framework/Librerie Principali:** Nessuno/Non rilevato

*Generato automaticamente per la catalogazione dei progetti.*
