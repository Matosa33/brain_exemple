<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — bios.md
════════════════════════════════════════════════════════════════════

RÔLE
  Point d'entrée UNIQUE du brain. Orchestre l'ordre de lecture et
  rappelle l'existence de tous les autres fichiers.
  Zone cérébrale : tronc cérébral — toujours actif, route les signaux.

QUAND LIRE — DEEP READ (lecture complète, pas de scan)
  EN TOUT PREMIER à chaque INIT de sous-to-do. Aucune exception.
  Même si tu crois le connaître par cœur. Le drift commence TOUJOURS par
  "je sais déjà ce qu'il y a dedans".

QUAND ÉCRIRE
  Rarement. SEULEMENT si :
  - Nouveau fichier brain ajouté
  - Ordre de lecture modifié
  - Brain version bumpée (changelog ↓)
  - Interdiction catégorique projet ajoutée/retirée
  - Commande projet ajoutée/modifiée

RÈGLES INTRANSIGEANTES
  R-BIOS-1 : Bios DOIT être scannable en < 30 secondes. Si gonfle :
             - détails techniques → context.md
             - état courant → state.md
             - règles détaillées → golden_rules.md
             - vocabulaire → glossary.md
  R-BIOS-2 : Bios.md est le DERNIER fichier créé au bootstrap.
             Il référence tous les autres, donc tous doivent exister d'abord.
  R-BIOS-3 : TOUTE mention de "fichier brain" DOIT être un lien markdown
             cliquable. Pas de "voir state" — utiliser [state](state.md).
  R-BIOS-4 : L'ordre de lecture est NUMÉROTÉ. Pas "suggéré", pas "indicatif".
             Skip d'une étape = violation.
  R-BIOS-5 : Brain version bumpée à chaque modification structurelle.
             Changelog en append-only.

SYNAPSES (rétro-propagation entre fichiers brain)
  ⬇ DÉCLENCHE en sortie : aucun (orchestrateur racine).
  ⬆ DÉCLENCHÉ en entrée :
    - Nouveau fichier brain créé/supprimé
    - Changement d'ordre de lecture
    - Nouvelle interdiction catégorique projet
    - Brain template upgrade (v2.1, v3.0...)
  🔗 RÉFÉRENCÉ PAR : tous les autres fichiers (via brain map en tête).

CHECKLIST PRÉ-ÉCRITURE
  □ Le fichier ajouté/modifié est-il listé dans l'arborescence ?
  □ Le fichier ajouté est-il dans l'ordre de lecture numéroté ?
  □ Si nouvelle règle absolue → ajoutée aussi dans golden_rules.md ?
  □ Brain version bumpée dans le changelog ?
  □ La brain map de TOUS les autres fichiers est-elle à jour ?

BUDGET DE LIGNES
  Cible : < 130 lignes. Hard limit : 180. Dépassement = STOP, restructure.

NE PAS METTRE ICI
  - Liste détaillée de tâches → to-do.md
  - État courant → state.md
  - Vocabulaire métier → glossary.md
  - Règles détaillées → golden_rules.md
  - Anti-patterns → erreur_a_ne_plus_faire.md
  - Décisions historiques → decisions.md
════════════════════════════════════════════════════════════════════
-->

# BIOS — Point d'entrée du brain

> 🧠 **Brain map** : **bios** · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

## Brain version & changelog

**Brain template version** : **v2.0**

| Version | Date | Changement principal |
|---|---|---|
| v1.0 | initial | 9 fichiers, 4 phases, analogie cérébrale |
| v2.0 | {{YYYY-MM-DD}} | + `method.md` `inventory.md` `brain_evolution.md` `_archive/`. + 12 règles intransigeantes. + synapses inter-fichiers. + R1 init-print-repo, R6 sous-todo atomique, R7 un-cycle-actif, R10 inventory-sync, R11 brain-meta-learn. |

## Projet

> {{À REMPLIR : 1 phrase. Nom + objectif + livrable final attendu.}}

## Arborescence brain/

```
brain/
├── bios.md                       ← CE FICHIER (tronc cérébral)
├── state.md                      ← où on en est MAINTENANT (mémoire de travail)
├── context.md                    ← QUOI + POURQUOI (mémoire épisodique, figé)
├── glossary.md                   ← vocabulaire projet (aire de Wernicke)
├── golden_rules.md               ← règles absolues (système limbique)
├── erreur_a_ne_plus_faire.md     ← pièges historiques tagués 🔴/🟡 (amygdale)
├── decisions.md                  ← journal ADR + INDEX (hippocampe)
├── learnings.md                  ← découvertes + ## Méta-brain (néocortex)
├── to-do.md                      ← cycle ACTIF uniquement (cortex préfrontal)
├── method.md                     ← discipline observer-avant-transformer
├── inventory.md                  ← carte structurelle du projet
├── brain_evolution.md            ← méta-cognition du brain lui-même
└── _archive/                     ← mémoire long-terme zéro-perte
    ├── README.md                 (politique zéro-perte)
    ├── cycles/                   (cycles terminés, _backlog.md inclus)
    ├── state_snapshots/          (états passés du brain)
    └── deprecated/               (plans abandonnés, ADR superseded)
```

## Ordre de lecture OBLIGATOIRE à chaque INIT

> Aucune exception. Skip = violation R-BIOS-4.

1. **[bios.md](bios.md)** (ce fichier) — orchestration + brain version
2. **[state.md](state.md)** — où on en est MAINTENANT, sous-to-do courante
3. **[context.md](context.md)** — QUOI + POURQUOI (scan rapide après assimilation)
4. **[inventory.md](inventory.md)** — carte projet — **+ exécuter `ls -R` du repo et croiser** (R1)
5. **[method.md](method.md)** — discipline observer-avant-transformer
6. **[glossary.md](glossary.md)** — vocabulaire (scan)
7. **[golden_rules.md](golden_rules.md)** — règles intransigeantes (**DEEP**)
8. **[erreur_a_ne_plus_faire.md](erreur_a_ne_plus_faire.md)** — pièges 🔴 (**DEEP**), 🟡 (scan)
9. **[decisions.md](decisions.md)** — via INDEX en tête, lecture ciblée sur sous-to-do courante
10. **[learnings.md](learnings.md)** — via INDEX, ciblée par thème + section `## Méta-brain`
11. **[brain_evolution.md](brain_evolution.md)** — leçons sur le brain lui-même (scan)
12. **[to-do.md](to-do.md)** — pointer sur la sous-to-do courante uniquement

## Structure d'une sous-to-do (5 phases NON-skippables)

| Phase | Action | Trace observable obligatoire |
|---|---|---|
| **1. INIT** | Relire brain/ dans l'ordre ci-dessus + `ls -R` du projet (R1) | Liste des fichiers lus + diff inventory.md si découverte |
| **2. LECTURE** | Identifier les fichiers PROJET à lire (évolutif au moment du RUN) | Liste des paths projet dans la sous-to-do |
| **3. RUN** | Exécuter UN seul livrable atomique (< 2h, 1-3 fichiers max — R6) | Commit(s) atomique(s) référencés |
| **4. VALIDATION** | Sample reading N≥20 unités (rows/cas/fichiers) — R9 | Notes de validation écrites |
| **5. RESTIT** | Update state + append errors/decisions/learnings + sync inventory + méta-brain | state.md écrasé + autres fichiers append vérifiés |

Une sous-to-do n'est **PAS** terminée tant que les 5 phases ne sont pas complètes. Pas de raccourci.

## Analogie cérébrale (mémo)

| Fichier | Zone | Rôle |
|---|---|---|
| bios | Tronc cérébral | Orchestration |
| state | Mémoire de travail | Conscience de l'instant |
| context | Mémoire épisodique | Quoi + pourquoi (figé) |
| glossary | Aire de Wernicke | Langage |
| golden_rules | Système limbique | Réflexes |
| errors | Amygdale | Évitement (🔴/🟡) |
| decisions | Hippocampe | Mémorisation chronologique |
| learnings | Néocortex | Intégration positive |
| to-do | Cortex préfrontal | Planification |
| method | Cortex pariétal | Discipline d'observation |
| inventory | Carte topographique | Conscience spatiale du projet |
| brain_evolution | Méta-cognition | Conscience de soi |
| _archive | Mémoire long-terme | Stockage zéro-perte |

## Commandes principales du projet

> {{À REMPLIR. Commandes minimales pour démarrer / tester / déployer.}}

```bash
{{setup command}}
{{run principal}}
{{test}}
```

## Interdictions catégoriques (non-négociables)

> Violation = STOP immédiat. Liste exhaustive dans [golden_rules.md](golden_rules.md).

- ❌ Skip INIT, LECTURE, RUN, VALIDATION ou RESTIT
- ❌ Append dans state.md (= overwrite obligatoire — R2)
- ❌ Supprimer une ligne de decisions.md / learnings.md / erreur_a_ne_plus_faire.md (R3)
- ❌ Commit credentials / secrets (R12)
- ❌ Sous-to-do contenant "et / + / aussi / and" dans son titre (= mega-chantier — R6)
- ❌ Plus d'1 cycle actif simultané (R7)
- ❌ Skip `ls -R` du projet à l'INIT (R1)
- ❌ {{À REMPLIR : interdiction projet-spécifique}}

## Démarrage immédiat

→ Lire [`state.md`](state.md) section "▶ Prochaine action".
