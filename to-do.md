<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — to-do.md
════════════════════════════════════════════════════════════════════

RÔLE
  Plan d'action hiérarchique en cycles atomiques.
  Analogue cérébral : cortex moteur préfrontal (planification).

QUAND LE LIRE
  À l'INIT, pour identifier la sous-to-do courante (pointée par state.md).

QUAND L'ÉCRIRE
  À chaque RESTIT :
  - Cocher la sous-to-do terminée
  - Ajouter les sous-to-do découvertes pendant le RUN
  - Réordonner si la priorité a changé

STRUCTURE STRICTE
  Hiérarchie à 3 niveaux :
    CYCLE N    → phase macro (jalons de ~1 journée)
    Sous-to-do N.N  → unité atomique exécutable (~30 min à 2 h)
    Phases        → INIT, LECTURE, RUN, RESTIT (obligatoires)

  Chaque sous-to-do suit OBLIGATOIREMENT les 4 phases :
    1. INIT      : relire brain/ dans l'ordre défini par bios.md
    2. LECTURE   : identifier les fichiers projet à lire (ÉVOLUTIF — affiner au moment du run)
    3. RUN       : exécuter
    4. RESTIT    : update state.md + erreurs + decisions + learnings + to-do

PHILOSOPHIE "ÉVOLUTIVE"
  Les sous-to-do sont rédigées MACRO. Les détails nano vont dans la phase
  LECTURE au moment du RUN, selon l'état actuel du code.
  Avant chaque RUN, se demander :
    "Dans l'état actuel du projet, quels fichiers dois-je lire pour
     nano-comprendre cette sous-to-do ?"

FORMAT D'UNE SOUS-TO-DO
  ### Sous-to-do N.N — {{titre macro}}
  - [ ] INIT : brain/ complet dans l'ordre bios.md
  - [ ] LECTURE (à affiner au run) : {{fichiers pertinents à ce moment}}
  - [ ] RUN :
    - action 1
    - action 2
  - [ ] RESTIT : update state.md + erreurs/decisions/learnings si applicable

GESTION DES SOUS-TO-DO TERMINÉES
  Une fois cochée, la ligne reste dans to-do.md (traçabilité).
  Un résumé 1-ligne est également ajouté dans state.md section "Historique".
════════════════════════════════════════════════════════════════════
-->

# TO-DO — {{nom_projet}}

## Structure d'une sous-to-do
Chaque sous-to-do = 4 phases atomiques : **INIT → LECTURE → RUN → RESTIT**.

---

## [CYCLE 1] — {{Nom macro du cycle 1, ex: "Bootstrap infrastructure"}}

### Sous-to-do 1.1 — {{titre macro}}
- [ ] INIT : brain/ complet dans l'ordre bios.md
- [ ] LECTURE (à affiner au run) : {{fichiers projet à lire}}
- [ ] RUN :
  - {{étape 1}}
  - {{étape 2}}
- [ ] RESTIT : update state.md (+ erreurs/decisions/learnings si applicable)

### Sous-to-do 1.2 — {{titre}}
- [ ] INIT
- [ ] LECTURE (à affiner) : {{...}}
- [ ] RUN :
  - {{...}}
- [ ] RESTIT

---

## [CYCLE 2] — {{Nom macro du cycle 2}}

### Sous-to-do 2.1 — {{titre}}
- [ ] INIT
- [ ] LECTURE (à affiner) : {{...}}
- [ ] RUN :
  - {{...}}
- [ ] RESTIT

---

## [CYCLE N] — {{Itération / corrections / optimisations}}
Créer dynamiquement les sous-to-do découvertes pendant les RUN des cycles précédents.
Structure identique : INIT / LECTURE / RUN / RESTIT.
