<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — method.md
════════════════════════════════════════════════════════════════════

RÔLE
  Discipline méthodologique du projet. Manuel de pensée.
  Zone cérébrale : cortex pariétal (intégration sensorielle, observation).
  Codifie : observer ce qui EST avant de proposer ce qui DEVRAIT ÊTRE.

QUAND LIRE
  À l'INIT (étape 5). Pas un scan : assimiler la discipline.
  DEEP READ avant tout cycle de transformation/audit/optimisation.

QUAND ÉCRIRE
  Rarement. Append-only sur section "## Évolution de la méthode" en fin.

RÈGLES INTRANSIGEANTES
  R-MTH-1 : Toute évolution de la méthode doit être justifiée par une
            observation empirique (pas une opinion).
  R-MTH-2 : Append-only sur "## Évolution de la méthode".
  R-MTH-3 : Les 5 disciplines D1-D5 sont la fondation universelle. Ne pas
            renommer/renuméroter sans bump du brain template.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Discipline appliquée pendant RUN → trace dans state.md
    - Si discipline révèle un anti-pattern → append errors.md
    - Si pattern positif → append learnings.md
  ⬆ DÉCLENCHÉ en entrée :
    - Pattern récurrent dans errors révèle une discipline manquante
    - Nouvelle classe de tâches (data, refactor, recherche) → may add discipline
  🔗 RÉFÉRENCÉ PAR : golden_rules.md R9 (validation qualitative), to-do.md phase RUN/VALIDATION.

BUDGET DE LIGNES
  Cible : < 200 lignes. Assimilable en 5 minutes.
════════════════════════════════════════════════════════════════════
-->

# MÉTHODE — Discipline d'observation avant transformation

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · **method** · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

## Principe central

> **Observer ce qui EST avant de proposer ce qui DEVRAIT ÊTRE.**

Avant de transformer, lire la donnée/code/situation réelle. Pas de % théoriques, pas de validations a priori, pas de "ça devrait marcher". Les chiffres viennent de l'observation, les règles émergent des chiffres.

## Pourquoi cette discipline

Tout projet non-trivial travaille sur du réel chaotique : data hétérogène, codebase legacy, contraintes implicites, edge cases inattendus. Toute hypothèse a priori se révèle fausse au moins une fois sur deux. La SEULE manière de progresser sans détruire est l'observation empirique.

## Les 5 disciplines (D1-D5)

### D1 — Lecture du réel avant toute action

**Avant** d'écrire un fix, une transformation, un override :
- Sampler N≥20 cas réels (rows / fichiers / appels API / messages)
- Lire les valeurs avec attention (ne pas `LIMIT 5`)
- Identifier les patterns inattendus
- **Documenter l'observation** dans le commit ou ADR

**Anti-pattern** : "je sais déjà que X devrait être Y" → faux ~30% du temps.

### D2 — Quantification observationnelle (pas théorique)

- Comptages réels (`SELECT COUNT(*) WHERE ...` / `grep -c`)
- Distributions (buckets de valeurs)
- Cohérence vs ranges connus du domaine
- **Pas de** "test de précision" sur données qui viennent du même biais que le pipeline.

**Anti-pattern** : "92.3% succès sur held-out" — le held-out vient de la même source biaisée. La mesure est elle-même biaisée.

### D3 — Sampling stratifié quand on doute

Si une décision implique un cut-off (ex: "consensus 3/3 only"), il faut **sampler par strate** (3/3 vs 2/3 vs 1/3) et lire MANUELLEMENT chaque échantillon. La règle finale émerge de la lecture, pas d'une intuition.

### D4 — Verdict tripartite : utilisable / partiel / inexploitable

Pas de % unique flouté. Pour chaque axe d'investigation :
- **utilisable** = le stakeholder final peut s'en servir directement
- **partiel** = exploitable avec workaround
- **inexploitable** = bloque le use case

**Anti-pattern** : "92.3% succès" — ne dit rien au stakeholder final.

### D5 — Versioning pour rollback

Toute amélioration produit une nouvelle version (`_v2`, `_p4`, `_alt`...), ne mute pas l'existant. Permet de rejouer l'observation entre versions et de rollback si drift observé.

## Workflow type d'une transformation

```
1. SAMPLER : extraire N≥20 cas réels avant toute modification
   → lire avec attention, prendre des notes

2. QUANTIFIER : comptages / distributions / range checks
   → état AVANT documenté

3. PROPOSER : règle qui ÉMERGE des observations (pas inverse)

4. IMPLÉMENTER : nouveau code/transformation écrit en _vN+1

5. AUDITER : ré-exécuter quantification sur _vN+1, comparer à _vN

6. DRIFT CHECK : si métriques dérivent au-delà des seuils projet → HALT + report

7. SAMPLER POST : N≥20 cas post-changement, vérifier que l'intent est respecté
   → R9 (validation qualitative bloquante)

8. PROMOUVOIR : seulement si tous les checks passent

9. ROLLBACK READY : laisser _vN intact pendant la période de rétention projet
```

## Le mindset anti-biais

### Ce qu'un agent NE doit PAS faire

1. Annoncer un succès sans avoir lu de cas post-changement
2. Imposer un seuil heuristique sans validation empirique
3. Supposer que la donnée est "raisonnable" sans vérifier
4. Mesurer la précision via les MÊMES sources qui ont produit l'erreur
5. Inventer un identifiant/golden cible qui n'existe pas dans le schéma
6. Faire un override silencieux sans pouvoir rollback

### Ce qu'un agent DOIT faire

1. Lire N≥20 cas réels AVANT de proposer une transformation
2. Pour tout seuil/règle : sampler par strate, classifier manuellement (D3)
3. Quantifier l'état AVANT et APRÈS (D2)
4. Versionner toute mutation (D5)
5. Si un référentiel cible n'existe pas → marquer `needs_enrichment`, pas inventer
6. Pour chaque step, fournir le script de rollback en commentaire

## Évolution de la méthode

> Append-only. Toute évolution justifiée par observation empirique (pas opinion).

- {{YYYY-MM-DD}} : création initiale (template brain v2).
- {{YYYY-MM-DD}} : {{évolution + observation déclencheuse}}
