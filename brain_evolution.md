<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — brain_evolution.md
════════════════════════════════════════════════════════════════════

RÔLE
  Méta-cognition du brain lui-même. Comment le brain a évolué AU FIL
  DE L'EXPÉRIENCE. Trace les ajustements de structure, règles, méthode.
  Zone cérébrale : méta-cognition (conscience de soi).

QUAND LIRE
  À l'INIT (étape 11). Scan rapide pour comprendre l'historique d'évolution
  du brain (et donc les ajustements de plasticité).

QUAND ÉCRIRE
  À chaque RESTIT contenant un méta-learning (R11).
  Append-only.

RÈGLES INTRANSIGEANTES
  R-EVO-1 : APPEND-ONLY. Jamais réécrire une entry passée.
  R-EVO-2 : Format strict d'une entry :
            ### YYYY-MM-DD — Titre méta-évolution
            **Déclencheur** : observation/erreur/pattern qui a forcé l'évolution
            **Changement** : ce qui a évolué dans le brain (fichier / règle / méthode)
            **Cross-ref** :
              - learnings.md `## Méta-brain` : {{nom-learning}}
              - errors.md (si déclenché par erreur) : {{nom-erreur}}
              - golden_rules.md (si nouvelle règle) : R-XX
              - decisions.md (si ADR formel) : D-XXX
            **Impact** : amélioration de plasticité attendue
  R-EVO-3 : CHAQUE entry doit être lié à au moins UN learning méta-brain dans
            learnings.md (R11 cross-ref bidirectionnelle).
  R-EVO-4 : Brain template version bumpée → mention explicite (v2.0 → v2.1).

DIFFÉRENCE AVEC learnings.md `## Méta-brain`
  - learnings ## Méta-brain : 1 ligne = 1 leçon (catalogue brut)
  - brain_evolution.md : narrative chronologique d'évolution (avec déclencheur, changement, impact)

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Évolution structurelle → may justify bump brain version dans bios.md changelog
    - Évolution règle → cross-ref obligatoire vers golden_rules.md
    - Évolution méthode → cross-ref vers method.md ## Évolution
  ⬆ DÉCLENCHÉ en entrée :
    - R11 (RESTIT brain-meta-learn)
    - File overflow détecté (R5 violation)
    - Pattern récurrent dans errors.md révélant faille structurelle
    - Bump brain template (v2.x → v2.x+1)
  🔗 RÉFÉRENCÉ PAR : learnings.md (## Méta-brain), bios.md (changelog).

CHECKLIST PRÉ-ÉCRITURE
  □ Déclencheur clairement décrit ?
  □ Cross-refs établies (learnings ##Méta-brain, errors, golden_rules, decisions) ?
  □ Si évolution structurelle → bump version dans bios.md ?
  □ Impact plasticité décrit ?

BUDGET DE LIGNES
  Pas de hard limit (append-only). Indicatif : 1 entry = 10-20 lignes.
  Si > 50 entries : segmenter par chapitres ## (ex: "v2.x", "v3.x").
════════════════════════════════════════════════════════════════════
-->

# BRAIN EVOLUTION — Méta-cognition du brain

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · **evolution** · [_archive](_archive/)

> Comment le brain de CE projet a évolué au fil de l'expérience.
> Cross-ref bidirectionnelle avec [learnings.md](learnings.md) section `## Méta-brain`.

---

## Format d'entry

```
### YYYY-MM-DD — Titre méta-évolution
**Déclencheur** : observation/erreur/pattern qui a forcé l'évolution
**Changement** : fichier / règle / méthode modifié
**Cross-ref** :
  - learnings.md ## Méta-brain : {{nom-learning}}
  - errors.md : {{nom-erreur si déclenché par erreur}}
  - golden_rules.md : R-XX (si nouvelle règle)
  - decisions.md : D-XXX (si ADR formel)
  - bios.md changelog : (si bump version)
**Impact** : amélioration de plasticité attendue
```

---

## Évolutions

### {{YYYY-MM-DD}} — Bootstrap brain v2.0 (template)

**Déclencheur** : bootstrap du projet, adoption du template brain v2.0.
**Changement** : 9 fichiers v1 + 3 nouveaux (method, inventory, brain_evolution) + `_archive/`.
**Cross-ref** :
- bios.md changelog : v1 → v2.0
**Impact** : 12 règles intransigeantes + synapses inter-fichiers + méta-cognition activée.

---

### {{YYYY-MM-DD}} — {{Titre première vraie évolution apprise par usage}}

**Déclencheur** : {{ex: file overflow détecté sur state.md à 90 lignes}}
**Changement** : {{ex: introduction R-STATE-4 hard limit 90 lignes}}
**Cross-ref** :
- learnings.md ## Méta-brain : {{nom}}
- errors.md : {{nom-erreur si applicable}}
- golden_rules.md : R-XX
**Impact** : {{ex: détection plus précoce du drift state.md}}

---
