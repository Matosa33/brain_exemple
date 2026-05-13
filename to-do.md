<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — to-do.md
════════════════════════════════════════════════════════════════════

RÔLE
  Plan d'action du CYCLE ACTIF UNIQUEMENT.
  Zone cérébrale : cortex préfrontal (planification du présent).
  PAS l'historique de tous les cycles. PAS un backlog géant.

QUAND LIRE
  À l'INIT, en dernier (étape 12). Pointe vers la sous-to-do courante.

QUAND ÉCRIRE
  À chaque RESTIT (cocher sous-to-do terminée + ajouter celles découvertes).
  À l'OUVERTURE d'un nouveau cycle (déplacer l'ancien vers _archive/cycles/).

RÈGLES INTRANSIGEANTES
  R-TODO-1 : UN SEUL cycle actif à la fois (R7). Cycle suivant pré-pensé
             toléré (1 max). PAS 3 cycles ouverts en parallèle.
  R-TODO-2 : Cycle terminé → MIGRER son contenu vers _archive/cycles/cycle_N.md.
             Ne PAS laisser en place "pour l'historique".
  R-TODO-3 : DEPRECATED / ANNULÉ → _archive/deprecated/. JAMAIS in-place.
  R-TODO-4 : Sous-to-do ATOMIQUE (R6) :
             - 1 SEUL livrable mesurable
             - < 2h estimé
             - 1-3 fichiers projet impactés MAX
             - Titre SANS "et / + / aussi / and / + également"
             - Si "et" dans le titre → SPLIT en plusieurs sous-todos
  R-TODO-5 : Sous-to-do = 5 phases checkbox INIT/LECTURE/RUN/VALIDATION/RESTIT.
             Aucune phase optionnelle. Aucun raccourci.
  R-TODO-6 : Backlog futur (idées de cycles à venir) → _archive/cycles/_backlog.md.
             PAS dans to-do.md actif.

ANTI-PATTERNS (drift réels observés)
  ❌ "Sous-todo 7.1.A — Fix #17 + Fix #18 + tentative bis + rebuild"
     → 4 livrables packagés. SPLIT en 7.1.A.1, 7.1.A.2, 7.1.A.3, 7.1.A.4.
  ❌ "Sous-todo 10 — Migrer tous les goldens vers contracts pro"
     → "Tous" = bulk indéfini. SPLIT par batch de 10 max, mesurable.
  ❌ Laisser CYCLE 0, 1, 2, 2bis, P3, 4, 5, 6, 7 TOUS dans to-do.md
     → Cas réel : to-do.md a ballooned à 798 lignes.
     → Migrer cycles terminés vers _archive/cycles/.
  ❌ Garder une sous-todo "[DEPRECATED]" in-place "pour mémoire"
     → Va dans _archive/deprecated/. Ici on garde le présent.
  ❌ Cycle qui contient Phase 0, 1, 2, 3, 8, 9, 10 (Phase 3 ANNULÉE !)
     → Soit redéfinir comme plusieurs cycles distincts, soit phases ordonnées sans trou.

EXEMPLES de sous-to-do CORRECTES (atomiques)
  ✓ "Sous-todo 1.1 — Créer src/parser/header_extractor.ts"
     (1 fichier, 1 livrable observable)
  ✓ "Sous-todo 1.2 — Tester header_extractor.ts sur 20 fichiers fixtures"
     (1 livrable mesurable : tests passent ou pas)
  ✓ "Sous-todo 2.1 — Ajouter golden density_kg_per_sqm dans schema/columns/"
     (1 fichier YAML, 1 ajout précis)

EXEMPLES de sous-to-do VIOLANTES (mega-chantier)
  ✗ "Sous-todo 1.1 — Refactor parser + cleaning + validation + integration test"
     → 4 livrables. SPLIT.
  ✗ "Sous-todo 8.A — Fix bug pivot wide_suffix + recheck routing + rebuild fact tables + update docs"
     → 4 livrables. SPLIT.
  ✗ "Sous-todo Phase 10 — Migration Data Contract complète"
     → "Complète" = bulk indéfini. SPLIT par batch.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Fin sous-to-do → update state.md (R-STATE-1)
    - Bug pendant RUN → append errors.md
    - Découverte positive → append learnings.md
    - Choix architectural → append decisions.md
    - Cycle terminé → migrer vers _archive/cycles/cycle_N.md (R-TODO-2)
    - Découverte fichier projet → update inventory.md (R10)
  ⬆ DÉCLENCHÉ en entrée :
    - RESTIT (cocher sous-to-do)
    - Découverte de sous-to-do nouvelle pendant RUN
    - Ouverture d'un nouveau cycle
  🔗 RÉFÉRENCÉ PAR : state.md (pointe sur sous-to-do courante), bios.md.

CHECKLIST PRÉ-ÉCRITURE
  □ Un seul cycle actif ?
  □ Chaque sous-todo a-t-elle UN seul livrable ? (test "et/+" interdit dans titre)
  □ Chaque sous-todo a-t-elle ses 5 checkboxes phases ?
  □ Cycle précédent terminé → migré vers _archive/cycles/ ?
  □ Deprecated → migré vers _archive/deprecated/ ?

BUDGET DE LIGNES
  Cible : < 100 lignes (1 cycle actif + 1 suivant pré-pensé). Hard limit : 200.
  Dépassement = STOP, migrer cycles terminés vers _archive.
════════════════════════════════════════════════════════════════════
-->

# TO-DO — Cycle actif uniquement

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · **to-do** · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

## Rappel atomicité d'une sous-to-do (R6)

> **1 livrable mesurable, < 2h, 1-3 fichiers max, titre SANS "et / + / aussi".**
> Sinon : SPLIT. Voir consigne en tête pour exemples corrects/violants.

Chaque sous-to-do suit **5 phases** : INIT → LECTURE → RUN → VALIDATION → RESTIT.

---

## [CYCLE {{N}}] — {{Nom macro du cycle actif}}

> Statut : 🟢 actif | démarré le {{YYYY-MM-DD}} | objectif : {{1 phrase}}

### Sous-to-do {{N.1}} — {{titre atomique}}
- [ ] **INIT** : brain/ complet (ordre bios.md) + `ls -R` du projet
- [ ] **LECTURE** (à affiner au RUN) : {{paths projet à lire}}
- [ ] **RUN** :
  - {{étape concrète}}
  - {{commit attendu}}
- [ ] **VALIDATION** : {{sample reading N≥20 — quoi observer}}
- [ ] **RESTIT** : update state.md + append errors/decisions/learnings si applicable + sync inventory.md si découverte + check méta-brain (R11)

### Sous-to-do {{N.2}} — {{titre atomique}}
- [ ] **INIT**
- [ ] **LECTURE** (à affiner) : {{...}}
- [ ] **RUN** :
  - {{...}}
- [ ] **VALIDATION** : {{...}}
- [ ] **RESTIT**

### Sous-to-do {{N.3}} — {{...}}
- [ ] **INIT**
- [ ] **LECTURE** (à affiner) : {{...}}
- [ ] **RUN** :
  - {{...}}
- [ ] **VALIDATION** : {{...}}
- [ ] **RESTIT**

---

## [CYCLE {{N+1}}] — {{Nom du cycle suivant pré-pensé}} (optionnel, 1 max)

> Statut : ⏳ pré-pensé | dépendances : sous-todos {{N.X, N.Y}}

### Sous-to-do {{N+1.1}} — {{titre macro provisoire}}
- (sera détaillé quand cycle N sera terminé)

---

## 📦 Cycles terminés

> Migrés vers [_archive/cycles/](\_archive/cycles/). Voir aussi [_archive/cycles/_backlog.md](\_archive/cycles/_backlog.md) pour idées futures.

- CYCLE {{N-1}} — {{titre}} → [_archive/cycles/cycle_{{N-1}}.md](\_archive/cycles/cycle_{{N-1}}.md)
- {{...}}
