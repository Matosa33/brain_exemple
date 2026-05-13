<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — _archive/README.md
════════════════════════════════════════════════════════════════════

RÔLE
  Politique zéro-perte du brain. Tout ce qui sort du brain ACTIF arrive
  ici. Rien n'est jamais supprimé.
  Zone cérébrale : mémoire long-terme (stockage non-actif mais accessible).

QUAND LIRE
  PAS à l'INIT (sinon dérivé : INIT exploserait). Lu seulement quand :
  - Une question pointe explicitement vers de l'historique
  - Audit du brain en cours
  - Recherche "comment on a résolu X dans le cycle Y"

QUAND ÉCRIRE
  À chaque clôture de cycle (R4), à chaque snapshot state.md majeur (R2),
  à chaque supersedure massive de plan (R-TODO-3).

RÈGLES INTRANSIGEANTES
  R-ARC-1 : ZÉRO-PERTE. Rien n'est jamais supprimé de _archive/.
            Si une archive devient "intéressante à oublier", on la marque
            `[no longer relevant]` mais on la garde.
  R-ARC-2 : Structure fixe :
            _archive/
            ├── cycles/                  cycles terminés
            │   ├── cycle_N.md           1 fichier par cycle terminé
            │   └── _backlog.md          idées de cycles à venir
            ├── state_snapshots/         snapshots state.md à des moments charnières
            │   └── state_YYYY-MM-DD.md
            └── deprecated/              plans abandonnés, ADR superseded
                ├── plans/               sous-todos / phases ANNULÉ
                └── decisions/           ADR taggués obsolete
  R-ARC-3 : Format de nom déterministe (cycle_N.md, state_YYYY-MM-DD.md).
            Pas de noms libres.
  R-ARC-4 : _archive/ N'EST PAS dans l'ordre de lecture INIT (bios.md).
            Lecture sur demande uniquement.

SYNAPSES
  ⬇ DÉCLENCHE en sortie : aucun (archive est terminale).
  ⬆ DÉCLENCHÉ en entrée :
    - R4 (cycle terminé → cycles/)
    - R2 (état brain majeur → state_snapshots/)
    - R-TODO-3 (plan deprecated → deprecated/)
    - R3 supersedure massive (ADR obsolete → deprecated/decisions/)
  🔗 RÉFÉRENCÉ PAR : golden_rules.md R4, to-do.md (cycles terminés),
                     state.md (snapshots avant write).
════════════════════════════════════════════════════════════════════
-->

# _ARCHIVE — Mémoire long-terme zéro-perte

> 🧠 **Brain map** : [bios](../bios.md) · [state](../state.md) · [context](../context.md) · [glossary](../glossary.md) · [golden_rules](../golden_rules.md) · [errors](../erreur_a_ne_plus_faire.md) · [decisions](../decisions.md) · [learnings](../learnings.md) · [to-do](../to-do.md) · [method](../method.md) · [inventory](../inventory.md) · [evolution](../brain_evolution.md) · **_archive**

## Politique : zéro-perte

Tout ce qui sort du brain actif arrive ici. **Rien n'est jamais supprimé.**

L'archive est :
- **Volumineuse** : pas de budget de lignes
- **Cherchable** : git grep + structure stable
- **Non lue à l'INIT** : préserve le coût de relecture du brain actif

## Structure

```
_archive/
├── README.md                       ← CE FICHIER (politique)
├── cycles/                         ← cycles terminés (R4)
│   ├── cycle_1.md                  (un fichier par cycle terminé)
│   ├── cycle_2.md
│   ├── ...
│   └── _backlog.md                 ← idées de cycles futurs (PAS dans to-do.md actif)
├── state_snapshots/                ← snapshots state.md à moments charnières (R2)
│   └── state_YYYY-MM-DD.md
└── deprecated/                     ← plans abandonnés, ADR superseded
    ├── plans/                      ← phases ANNULÉ, sous-todos abandonnées
    └── decisions/                  ← ADR taggés [obsolete]
```

## Quand migrer vers _archive ?

| Élément | Source | Destination | Trigger |
|---|---|---|---|
| Cycle terminé | to-do.md | `cycles/cycle_N.md` | Clôture du cycle (R4) |
| État ancien | state.md | `state_snapshots/state_YYYY-MM-DD.md` | Snapshot avant write majeur (R2) |
| Plan abandonné | to-do.md (DEPRECATED/ANNULÉ) | `deprecated/plans/` | Décision d'abandon (R-TODO-3) |
| ADR obsolete | decisions.md | `deprecated/decisions/` | Supersedure (R3) — mais l'entry reste dans decisions.md taggée `[superseded]` |
| Idée future de cycle | to-do.md (proposition) | `cycles/_backlog.md` | Ne rentre pas dans cycle actif (R7) |

## Comment retrouver une info archivée ?

```bash
# Tous les fichiers archive
ls -R _archive/

# Recherche full-text
grep -r "nom-erreur-kebab" _archive/

# Cycle spécifique
cat _archive/cycles/cycle_N.md
```

## Format d'un fichier archive

### `cycles/cycle_N.md`

```markdown
# CYCLE N — {{titre}}

**Période** : YYYY-MM-DD → YYYY-MM-DD
**Statut final** : ✅ terminé | ⏹ stoppé | 🔁 reconfiguré en cycle M
**Objectif** : {{1 phrase}}

## Sous-todos

### Sous-todo N.1 — {{titre}} (✅ terminée YYYY-MM-DD)
- INIT : ✅
- LECTURE : ✅
- RUN : ✅ — {{résultat}}
- VALIDATION : ✅ — {{notes}}
- RESTIT : ✅

### Sous-todo N.2 — {{...}}
...

## Bilan
{{Ce qui a été produit, learnings clés (cross-ref learnings.md), erreurs (cross-ref errors.md), décisions (cross-ref D-XXX).}}
```

### `state_snapshots/state_YYYY-MM-DD.md`
Copie verbatim de state.md à un moment charnière (fin de cycle majeur, pivot projet, bump brain version).

### `deprecated/plans/`
Plans / sous-todos abandonnés avec note du pourquoi de l'abandon.

### `deprecated/decisions/`
ADR taggés `[obsolete]` (NB : ils restent AUSSI dans decisions.md actif avec tag, ne pas supprimer).
