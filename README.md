# brain_exemple — v2

> Template réutilisable de **« cerveau de projet »** — une mémoire persistante structurée pour organiser tout projet technique (dev, recherche, data, audit, IA-assisté…).

**Version actuelle : v2.0** — voir [bios.md](bios.md) changelog pour l'évolution.

---

## Le problème

Quand tu reprends un projet après une pause, ou collabores avec un agent IA (Claude Code, Cursor, Copilot…), ou qu'un collègue arrive sur le projet — la même question revient :

> *« Bon, on en était où déjà ? Pourquoi on a fait ce choix ? Quelles erreurs on a déjà commises ? »*

Sans mémoire externe structurée, on perd du temps, on refait les mêmes erreurs, et on oublie pourquoi telle décision a été prise.

**Pire encore** : avec un brain v1 mal entretenu, on observe en pratique des drifts massifs : `state.md` qui balloon à 700+ lignes, `to-do.md` qui empile tous les cycles passés, des dossiers entiers du projet ignorés du brain pendant des semaines. La v2 répond à ces drifts par des règles **intransigeantes**.

## La solution : un brain structuré comme un cerveau, avec plasticité contrôlée

Ce template propose **12 fichiers + 1 dossier d'archive**, chacun avec :
- Un **rôle unique** (analogie cérébrale stricte)
- Des **consignes intransigeantes** en tête (RÔLE, QUAND LIRE, QUAND ÉCRIRE, RÈGLES, ANTI-PATTERNS, SYNAPSES, CHECKLIST, BUDGET)
- Une **brain map** en tête (1 ligne, liens vers tous les autres → robustness en lecture isolée)
- Des **synapses inter-fichiers** documentées (rétro-propagation explicite)

| Fichier | Analogue cérébral | Rôle |
|---|---|---|
| [bios.md](bios.md) | Tronc cérébral | Orchestration + ordre de lecture |
| [state.md](state.md) | Mémoire de travail | Où on en est **MAINTENANT** (overwrite strict) |
| [context.md](context.md) | Mémoire épisodique | QUOI + POURQUOI (figé) |
| [glossary.md](glossary.md) | Aire de Wernicke | Lexique projet |
| [golden_rules.md](golden_rules.md) | Système limbique | Règles absolues (R1-R12 universelles + projet) |
| [erreur_a_ne_plus_faire.md](erreur_a_ne_plus_faire.md) | Amygdale | Pièges 🔴 critiques / 🟡 mineurs |
| [decisions.md](decisions.md) | Hippocampe | Journal ADR + INDEX en tête |
| [learnings.md](learnings.md) | Néocortex | Découvertes thématiques + section `## Méta-brain` |
| [to-do.md](to-do.md) | Cortex préfrontal | **Cycle actif uniquement** (R7) |
| [method.md](method.md) ⭐ NEW | Cortex pariétal | Discipline observer-avant-transformer |
| [inventory.md](inventory.md) ⭐ NEW | Carte topographique | Carte structurelle du projet (R1 sync) |
| [brain_evolution.md](brain_evolution.md) ⭐ NEW | Méta-cognition | Comment le brain a évolué |
| [_archive/](_archive/) ⭐ NEW | Mémoire long-terme | Zéro-perte. Cycles terminés, snapshots, deprecated. |

## Cycle atomique d'une sous-tâche (5 phases)

```
INIT       → relire brain/ dans l'ordre bios.md + `ls -R` du projet (R1)
LECTURE    → identifier fichiers projet à lire pour cette sous-tâche
RUN        → exécuter UN seul livrable atomique (R6 — pas mega-chantier)
VALIDATION → sample reading N≥20 unités (R9 — pas % théorique)
RESTIT     → update state + append errors/decisions/learnings + sync inventory + check méta-brain (R11)
```

Une sous-tâche **n'est PAS terminée** tant que les 5 phases ne sont pas complètes.

## Les 12 règles intransigeantes (universelles v2)

Voir [golden_rules.md](golden_rules.md) pour le détail.

| ID | Nom | Pourquoi |
|---|---|---|
| R1 | `init-print-repo` | `ls -R` à chaque INIT pour ne plus ignorer une partie du projet |
| R2 | `state-overwrite-strict` | state.md écrasé entièrement, pas appendé |
| R3 | `append-only-historiques` | decisions/learnings/errors : jamais supprimer une ligne |
| R4 | `archive-on-completion` | cycles terminés → `_archive/cycles/` |
| R5 | `budget-fichier-respecté` | budget de lignes par fichier — overflow = HALT |
| R6 | `sous-todo-atomique` | 1 livrable < 2h, 1-3 fichiers max, pas de "et/+" dans le titre |
| R7 | `un-cycle-actif` | 1 cycle actif max + 1 suivant pré-pensé |
| R8 | `5-phases-non-skippables` | INIT, LECTURE, RUN, VALIDATION, RESTIT — toutes obligatoires |
| R9 | `validation-qualitative-bloquante` | sample reading N≥20 avant RESTIT |
| R10 | `inventory-sync-restit` | RESTIT inclut sync inventory si découverte |
| R11 | `brain-meta-learn` | RESTIT inclut "qu'a appris le brain sur lui-même ?" |
| R12 | `no-credentials` | jamais de secrets commités |

## Synaptic mesh : la rétro-propagation entre fichiers

Chaque fichier porte un **bloc SYNAPSES** dans son commentaire de tête :
- ⬇ **DÉCLENCHE en sortie** : quand tu modifies CE fichier, quoi mettre à jour ailleurs
- ⬆ **DÉCLENCHÉ en entrée** : ce fichier doit être mis à jour quand …
- 🔗 **RÉFÉRENCÉ PAR** : qui te cite

Plus chaque fichier porte en tête une **brain map** d'une ligne avec liens markdown vers tous les autres → si on lit un fichier en isolation, on sait immédiatement que les 12 autres existent + comment y accéder. Coût : ~1 ligne par fichier.

## Comment le brain se bonifie avec l'expérience

3 mécanismes de méta-cognition :

1. **Section `## Méta-brain` dans [learnings.md](learnings.md)** : tout ce que le brain découvre SUR LUI-MÊME (faille de règle, file overflow, role-mix, etc.) — alimentée par R11 à chaque RESTIT.
2. **[brain_evolution.md](brain_evolution.md)** : timeline narratif des évolutions du brain, avec déclencheur + changement + cross-refs + impact plasticité.
3. **Brain version + changelog dans [bios.md](bios.md)** : trace formelle des bumps du template (v2.0, v2.1, v3.0…).

À chaque cycle, le brain devient plus précis sans gonfler (l'archive absorbe le poids).

## Utilisation

### Bootstrap d'un nouveau projet

```bash
# 1. Cloner le template
git clone https://github.com/Matosa33/brain_exemple.git my_project/brain
cd my_project/brain
rm -rf .git LICENSE README.md   # garder seulement les fichiers brain

# 2. Créer les sous-dossiers d'archive
mkdir -p _archive/cycles _archive/state_snapshots _archive/deprecated

# 3. Remplir dans cet ordre (voir consignes en tête de chaque fichier)
```

**Ordre de remplissage** :
1. [glossary.md](glossary.md) — vocabulaire
2. [context.md](context.md) — pourquoi/quoi
3. [inventory.md](inventory.md) — `ls -R` du projet structuré (R1 baseline)
4. [method.md](method.md) — adapter la discipline si besoin (template universel)
5. [decisions.md](decisions.md) — premières ADR
6. [golden_rules.md](golden_rules.md) — ajouter règles projet-spécifiques (R13+)
7. [erreur_a_ne_plus_faire.md](erreur_a_ne_plus_faire.md) — pièges connus du domaine
8. [learnings.md](learnings.md) — vide au début
9. [brain_evolution.md](brain_evolution.md) — entry initiale v2.0
10. [to-do.md](to-do.md) — premier cycle actif
11. [state.md](state.md) — état initial
12. [bios.md](bios.md) — **EN DERNIER** (référence tous les autres)

### À chaque session de travail

```bash
# 1. INIT (obligatoire — voir bios.md)
cat brain/bios.md           # ordre de lecture + brain version
cat brain/state.md          # où on en est
ls -R                        # R1 — croiser avec brain/inventory.md
# … relire les autres dans l'ordre

# 2. Travailler sur la sous-todo courante (LECTURE → RUN → VALIDATION)

# 3. RESTIT obligatoire avant de fermer (cf bios.md)
```

## Principes de maintenance par fichier

| Fichier | Mode | Budget cible |
|---|---|---|
| bios.md | Évolution lente | < 130 lignes |
| state.md | **Écrasement strict** (R2) | < 60 lignes |
| context.md | Figé (changement = ADR) | < 300 lignes |
| glossary.md | Append organisé | pas de limit |
| golden_rules.md | Évolution rare | < 150 lignes |
| erreur_a_ne_plus_faire.md | **Append-only** + tags 🔴/🟡 | pas de limit (segmenter au-delà de 80) |
| decisions.md | **Append-only** + INDEX en tête | pas de limit |
| learnings.md | **Append-only** thématique + `## Méta-brain` | pas de limit (segmenter > 400) |
| to-do.md | Cycle actif uniquement | < 100 lignes |
| method.md | Évolution rare, append "## Évolution" | < 200 lignes |
| inventory.md | Sync R1/R10 | < 300 lignes |
| brain_evolution.md | **Append-only** | pas de limit |
| _archive/ | **Zéro-perte** — rien ne disparaît | volumineux OK |

## Pourquoi v2 (vs v1)

La v1 du brain (9 fichiers) a été éprouvée sur projets réels. Les drifts observés ont nourri la v2 :

| Drift v1 | Mécanisme v2 |
|---|---|
| state.md ballooned 700+ lignes via "Précédente update —" | R2 + checklist pré-écriture + R5 budget |
| to-do.md cumule tous cycles passés + DEPRECATED in-place | R4 (`_archive/cycles/`) + R7 (1 cycle actif max) |
| Dossier critique du projet ignoré 3 semaines | R1 (`ls -R` à l'INIT) + [inventory.md](inventory.md) + R10 (sync RESTIT) |
| decisions.md 1000+ lignes sans index | INDEX obligatoire en tête |
| learnings.md chronologique illisible | Thématique obligatoire + INDEX |
| Erreurs sans hiérarchie de gravité | Tags 🔴 critiques / 🟡 mineurs |
| Mega-chantiers de 8 sous-todos en parallèle | R6 (atomicité) + R7 (1 cycle) + exemples corrects/violants |
| Pas de discipline d'observation | [method.md](method.md) + R9 validation qualitative |
| Brain n'apprend pas de lui-même | R11 + `## Méta-brain` + [brain_evolution.md](brain_evolution.md) |

## Compatible humains ET agents IA

- Les **consignes en tête** sont lisibles par humains ET parsables par agents (LLM)
- Les **brain maps** en tête sont des liens markdown standard
- Les **synapses** sont une convention texte simple
- Le **format ADR** dans decisions.md est standard
- Les **checkboxes** de to-do.md sont GitHub-Flavored Markdown

## Licence

MIT — utilise, modifie, partage librement.

## Contribuer

Issues + PRs bienvenues. La v2 elle-même est née de l'itération pratique. Si tu observes un nouveau drift dans ton usage → propose une règle.
