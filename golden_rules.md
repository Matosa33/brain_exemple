<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — golden_rules.md
════════════════════════════════════════════════════════════════════

RÔLE
  Règles ABSOLUES non-négociables. Réflexes du brain.
  Zone cérébrale : système limbique.

QUAND LIRE — DEEP READ
  À chaque INIT (étape 7). Lecture COMPLÈTE, pas de scan.
  Doit être scannable en < 1 minute.

QUAND ÉCRIRE
  Rarement. Quand une règle absolue est identifiée et validée par usage.

RÈGLES INTRANSIGEANTES (méta — sur ce fichier lui-même)
  R-GR-1 : Liste numérotée. R1, R2, ... incrémental, ne jamais réutiliser un numéro.
  R-GR-2 : Format strict : **nom-kebab-case** : règle impérative au présent.
           Sous-bullet : "*Pourquoi*" en 1 ligne (cause documentée).
           Sous-bullet : "*Comment appliquer*" en 1 ligne.
  R-GR-3 : Une règle mérite sa place ici SEULEMENT si :
           - Sa violation cause casse immédiate OU bug silencieux grave
           - S'applique à TOUS les cas du projet, sans exception métier
           - N'est PAS déductible du contexte (doit être explicitée)
           Si exceptions possibles → va dans context.md, pas ici.
  R-GR-4 : Section "## Règles universelles (template brain v2)" : ne pas
           modifier sans bump du brain template (bios.md changelog).
  R-GR-5 : 12 universelles + max ~15-20 projet-spécifiques.
           Au-delà : c'est probablement du "nice to have" qui dilue les vraies règles.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Nouvelle règle → liste interdictions catégoriques de bios.md
    - Règle créée depuis pattern observé → cross-ref vers decisions.md
  ⬆ DÉCLENCHÉ en entrée :
    - Pattern récurrent dans errors.md → may justify new rule
    - Décision méta (D-XXX) → may create new rule
  🔗 RÉFÉRENCÉ PAR : bios.md (interdictions), decisions.md, errors.md.

BUDGET DE LIGNES
  Cible : < 150 lignes. Hard limit : 250.
════════════════════════════════════════════════════════════════════
-->

# GOLDEN RULES — Règles absolues non-négociables

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · **golden_rules** · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

> Violation d'une règle = STOP immédiat. Pas de "best effort", pas de "si possible".

---

## Règles universelles du brain template v2 (R1-R12)

### R1 — init-print-repo
À chaque INIT, exécuter OBLIGATOIREMENT `ls -R` (ou équivalent OS) du projet depuis la racine. Croiser avec [inventory.md](inventory.md).
- *Pourquoi* : sans ça, des parties entières du projet restent invisibles au brain (cas documenté : 3 semaines à ignorer un dossier critique).
- *Comment appliquer* : si un chemin du `ls -R` n'est pas dans inventory.md → STOP, mettre à jour inventory AVANT de continuer la sous-to-do.

### R2 — state-overwrite-strict
[state.md](state.md) est ÉCRASÉ entièrement à chaque update. Le nouveau contenu remplace l'ancien. Pas d'append déguisé.
- *Pourquoi* : state = mémoire de travail = présent. Accumulation chronologique = file qui balloon (cas documenté : 711 lignes).
- *Comment appliquer* : avant write, scanner l'ancien, migrer ce qui mérite mémoire long-terme (decisions / learnings / `_archive/state_snapshots/`), PUIS effacer puis réécrire. Si "Précédente update —" ou date antérieure apparaît → violation détectée.

### R3 — append-only-historiques
[decisions.md](decisions.md), [learnings.md](learnings.md), [erreur_a_ne_plus_faire.md](erreur_a_ne_plus_faire.md) : JAMAIS supprimer une ligne.
- *Pourquoi* : ce sont des journaux. Réécrire l'histoire = perte de traçabilité.
- *Comment appliquer* : si une entry devient obsolète, ajouter une NOUVELLE entry "supersedes D-XXX" — l'ancienne reste, taguée `[superseded]`.

### R4 — archive-on-completion
Cycle terminé → contenu migre vers [_archive/cycles/cycle_N.md](\_archive/cycles/). [to-do.md](to-do.md) actif ne porte QUE le cycle courant (+ optionnellement 1 cycle suivant pré-pensé).
- *Pourquoi* : sans archivage, le brain actif gonfle et l'INIT devient intractable.
- *Comment appliquer* : à la clôture d'un cycle, copier ses sous-todos vers `_archive/cycles/cycle_N.md`, puis supprimer la section de to-do.md. DEPRECATED/ANNULÉ → `_archive/deprecated/`, jamais in-place.

### R5 — budget-fichier-respecté
Chaque fichier brain a une cible de lignes déclarée dans son commentaire de tête. Dépassement >50% = HALT, restructure obligatoire AVANT toute nouvelle écriture.
- *Pourquoi* : R1 (init complet) devient impossible si le brain explose en taille. Budget = contrainte de plasticité.
- *Comment appliquer* : check ligne count avant chaque write. Si over → migrer/splitter d'abord.

### R6 — sous-todo-atomique
Une sous-to-do = **1 SEUL livrable mesurable**, **< 2h estimé**, **1-3 fichiers projet impactés MAX**. Titre SANS "et / + / aussi / and".
- *Pourquoi* : mega-chantier = drift garanti (cas documenté : sous-todos avec 4 livrables packagés).
- *Comment appliquer* : test linguistique au moment de l'écriture. Si "et/+/aussi" dans le titre → SPLIT en plusieurs sous-todos. Si description fait > 5 bullet RUN → SPLIT.

### R7 — un-cycle-actif
À tout instant : **1 cycle actif** + 0 ou 1 cycle suivant pré-pensé. Pas plus.
- *Pourquoi* : ouvrir plusieurs cycles en parallèle = perte de focus, drift de granularité.
- *Comment appliquer* : autres idées de cycles → [_archive/cycles/_backlog.md](\_archive/cycles/_backlog.md). Pas dans to-do.md actif.

### R8 — 5-phases-non-skippables
Chaque sous-to-do suit INIT → LECTURE → RUN → VALIDATION → RESTIT. Toutes obligatoires. Trace observable requise pour chaque check.
- *Pourquoi* : skipper INIT = drift mémoire ; skipper VALIDATION = succès théorique ; skipper RESTIT = perte de leçon.
- *Comment appliquer* : checkboxes dans to-do.md. Ne pas cocher sans trace (commit, notes, fichiers listés).

### R9 — validation-qualitative-bloquante
Avant RESTIT, faire un **sample reading explicite de N≥20 unités** (rows si data, cas si logique, fichiers si refactor). Lecture humaine attentive, pas `LIMIT 5`.
- *Pourquoi* : % théorique de succès = théâtre. Seule l'observation directe valide.
- *Comment appliquer* : voir [method.md](method.md) section "Workflow phénoménologique". RESTIT impossible sans VALIDATION écrite (notes de ce qui a été observé).

### R10 — inventory-sync-restit
À chaque RESTIT, se poser : "Ai-je découvert un fichier/dossier que [inventory.md](inventory.md) ne connaît pas ?" Si oui, update inventory.md AVANT de clore.
- *Pourquoi* : brain qui ignore une partie du projet = drift garanti (cas documenté : dossier critique ignoré 3 semaines).
- *Comment appliquer* : diff entre `ls -R` actuel et inventory.md → ajouter les nouveaux paths avec leur rôle.

### R11 — brain-meta-learn
À chaque RESTIT, se poser : "Qu'a appris le brain sur lui-même ce cycle ?" Si quelque chose (faille de règle, file overflow détecté, role-mix, etc.), append dans [learnings.md](learnings.md) section `## Méta-brain` + cross-ref dans [brain_evolution.md](brain_evolution.md).
- *Pourquoi* : sans méta-cognition, le brain n'évolue pas avec l'expérience.
- *Comment appliquer* : 1 question explicite dans la phase RESTIT.

### R12 — no-credentials
Jamais de secrets / tokens / mots de passe / clés API commités, ni dans le brain ni dans le code.
- *Pourquoi* : sécurité absolue.
- *Comment appliquer* : `.env` + `.gitignore`. Pre-commit hook si possible.

---

## Règles projet-spécifiques

> {{À COMPLÉTER. Numérotation R13, R14, ... — continuer la séquence.}}

### R13 — {{nom-règle-kebab-case}}
{{Règle impérative au présent.}}
- *Pourquoi* : {{cause documentée}}
- *Comment appliquer* : {{action concrète}}

### R14 — {{nom}}
...

---

> Pour les anti-patterns détaillés correspondant à chaque règle violée → [erreur_a_ne_plus_faire.md](erreur_a_ne_plus_faire.md).
