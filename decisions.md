<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — decisions.md
════════════════════════════════════════════════════════════════════

RÔLE
  Journal chronologique des décisions architecturales/stratégiques (ADR).
  Zone cérébrale : hippocampe (mémorisation chronologique long-terme).

QUAND LIRE
  À l'INIT (étape 9) via INDEX en tête (lecture ciblée).
  DEEP read d'une entry quand on se demande "pourquoi on a fait ça ?".

QUAND ÉCRIRE
  À chaque décision non-triviale (choix architectural, design, scope, outils).
  Append-only.

RÈGLES INTRANSIGEANTES
  R-DEC-1 : APPEND-ONLY (R3). Une décision obsolète → ajouter une NOUVELLE
            entry "supersedes D-XXX". L'ancienne reste, status `superseded by D-YYY`.
  R-DEC-2 : Numérotation D-001, D-002, ... STRICT incrémental.
            Jamais réutiliser un ID. Jamais skip un nombre.
  R-DEC-3 : INDEX EN TÊTE obligatoire (1 ligne par décision).
            Sans index, "lecture ciblée" promise par bios.md devient impossible
            (cas réel : 1066 lignes sans index = file illisible).
  R-DEC-4 : Format strict par entry :
            ### D-XXX — YYYY-MM-DD — Titre court
            **Contexte** : 1-2 lignes (le problème qui se posait)
            **Décision** : 1 phrase claire (ce qui a été choisi)
            **Alternatives rejetées** : avec raison du rejet
            **Conséquences** : impact concret
            **Status** : active | superseded by D-YYY | obsolete
  R-DEC-5 : Critère pour ENTRY : décision entre 2+ alternatives valides,
            dont quelqu'un pourrait plus tard demander "pourquoi ?".
            PAS pour : renommages, refactors locaux, choix triviaux.

ANTI-PATTERNS
  ❌ Modifier une ancienne décision rétroactivement → R3 violé.
     → Créer D-YYY qui supersedes D-XXX. Garder D-XXX intact.
  ❌ Pas d'index en tête → recherche impossible.
     → Réindexer dès l'ajout d'une nouvelle entry.
  ❌ Décision détaillée copiée aussi dans state.md
     → state.md ne référence QUE l'ID, jamais le contenu.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Décision méta-règle → may créer entry dans golden_rules.md (cross-ref)
    - Décision qui rend obsolète une autre → tag [superseded] sur l'ancienne
    - Update du compteur "3 dernières" dans state.md
  ⬆ DÉCLENCHÉ en entrée :
    - Choix entre alternatives valides
    - Reversal d'une décision antérieure → nouvelle entry supersedes
    - Pattern récurrent dans learnings → may justify ADR formel
  🔗 RÉFÉRENCÉ PAR : state.md (3 dernières), errors.md (justification),
                     learnings.md (suite logique).

CHECKLIST PRÉ-ÉCRITURE
  □ Numéro D-XXX = max actuel + 1, jamais réutilisé ?
  □ Index en tête mis à jour ?
  □ Format strict respecté (Contexte / Décision / Alternatives / Conséquences / Status) ?
  □ Si supersedes une autre → tag [superseded by D-XXX] sur l'ancienne ?

BUDGET DE LIGNES
  Pas de hard limit (append-only). Mais l'INDEX EN TÊTE devient critique
  au-delà de ~20 ADR. Au-delà de ~100 ADR → segmenter en chapitres ## par
  période/thème.
════════════════════════════════════════════════════════════════════
-->

# DECISIONS — Journal ADR

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · **decisions** · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

---

## 📑 INDEX (lecture ciblée — 1 ligne par décision)

> Mis à jour à chaque ajout. Format : `D-XXX — YYYY-MM-DD — titre — [status]`

- {{D-001 — YYYY-MM-DD — titre court — active}}
- {{D-002 — YYYY-MM-DD — ... — active}}
- {{D-003 — YYYY-MM-DD — ... — superseded by D-007}}
- ...

---

## Format d'entrée

```
### D-XXX — YYYY-MM-DD — Titre court
**Contexte** : 1-2 lignes (le problème qui se posait)
**Décision** : ce qui a été choisi (1 phrase claire)
**Alternatives rejetées** :
- {{alt 1}} — raison du rejet
- {{alt 2}} — raison du rejet
**Conséquences** : impact concret (temps, scope, risques, contraintes futures)
**Status** : active | superseded by D-YYY | obsolete
```

---

## Décisions

### D-001 — {{YYYY-MM-DD}} — {{Exemple — à remplacer ou supprimer}}

**Contexte** : pourquoi cette décision s'est posée (le problème à résoudre)
**Décision** : ce qui a été retenu
**Alternatives rejetées** :
- {{alternative A}} — raison du rejet
- {{alternative B}} — raison du rejet
**Conséquences** : impact concret (temps, scope, risques, contraintes futures)
**Status** : active

---
