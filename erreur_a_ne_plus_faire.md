<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — erreur_a_ne_plus_faire.md
════════════════════════════════════════════════════════════════════

RÔLE
  Catalogue d'erreurs historiques pour ne jamais les répéter.
  Zone cérébrale : amygdale (évitement, priorisation du danger).

QUAND LIRE
  À chaque INIT (étape 8).
  🔴 Critiques : DEEP READ (lecture attentive, chaque ligne)
  🟡 Mineurs : scan rapide

QUAND ÉCRIRE
  Dès qu'une erreur est commise OU évitée de justesse.
  Append-only. Pas de suppression JAMAIS.

RÈGLES INTRANSIGEANTES
  R-ERR-1 : APPEND-ONLY (R3). Jamais supprimer une ligne. Si compréhension
            s'affine, reformuler la description mais garder le nom kebab-case.
  R-ERR-2 : Format strict : `- 🔴/🟡 **nom-erreur-kebab-case** : description courte.`
            Le tag de priorité est OBLIGATOIRE.
  R-ERR-3 : Priorité :
            🔴 = critique : a causé / pourrait causer 1h+ de rework, perte de
                 données, ou bug silencieux grave.
            🟡 = mineur : friction ou confusion sans perte majeure.
  R-ERR-4 : Section "## 🔴 Critiques (lecture obligatoire à chaque INIT)"
            EN TÊTE. Les 🟡 viennent après par thèmes.
  R-ERR-5 : Le nom kebab-case devient un identifiant stable, citable depuis
            decisions.md, learnings.md, state.md.

ANTI-PATTERNS (sur ce fichier lui-même)
  ❌ Tout au même niveau sans priorité
     → L'amygdale ne sait plus crier le bon danger.
  ❌ Description vague "ne pas faire X"
     → Décrire le CONTEXTE et la CONSÉQUENCE observée.
  ❌ Supprimer une erreur "qu'on ne fait plus" → R3 violé.
     → Garder en place ; sa présence rappelle la leçon.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Pattern récurrent → may justify nouvelle règle dans golden_rules.md
    - Erreur méta-brain → cross-ref dans brain_evolution.md
    - Cause profonde → may trigger update de method.md
  ⬆ DÉCLENCHÉ en entrée :
    - Erreur observée pendant RUN
    - Erreur évitée de justesse (importante : signal préventif)
    - Anti-pattern détecté dans review
  🔗 RÉFÉRENCÉ PAR : decisions.md (justifications), state.md (dernier piège),
                     learnings.md (l'inverse positif).

CHECKLIST PRÉ-ÉCRITURE
  □ Tag 🔴 ou 🟡 ajouté ?
  □ Description précise (contexte + conséquence) ?
  □ Si 🔴 → ajoutée DANS LA SECTION CRITIQUES en tête ?
  □ Si pattern récurrent → ai-je proposé une nouvelle règle dans golden_rules.md ?

BUDGET DE LIGNES
  Pas de hard limit (append-only). Mais si > 80 entrées : segmenter par
  thème (sections ## après les 🔴).

DIFFÉRENCE AVEC learnings.md
  - errors : ce qu'il ne faut PAS faire (signal négatif d'évitement)
  - learnings : ce qui FONCTIONNE bien (signal positif d'intégration)
════════════════════════════════════════════════════════════════════
-->

# ERREURS À NE PLUS JAMAIS REFAIRE

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · **errors** · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

> Append-only. Format strict : `- 🔴/🟡 **nom-erreur-kebab-case** : description.`

---

## 🔴 Critiques (lecture obligatoire à chaque INIT)

> Erreurs ayant causé ou risquant de causer 1h+ de rework, perte de données, ou bug silencieux grave.

- 🔴 **{{nom-erreur-1}}** : {{contexte précis + conséquence observée}}.
- 🔴 **{{nom-erreur-2}}** : ...

---

## 🟡 Mineurs (scan à l'INIT, groupés par thème)

### {{Thème 1 — ex: "Ingestion / parsing"}}

- 🟡 **{{nom-erreur}}** : ...
- 🟡 **{{...}}** : ...

### {{Thème 2 — ex: "Gestion d'état / reproductibilité"}}

- 🟡 **{{...}}** : ...

### {{Thème 3 — ex: "Brain hygiene"}}

- 🟡 **{{...}}** : ...

---

## Anti-patterns recurrents → ont engendré une règle

> Quand un anti-pattern revient, il devient une règle dans [golden_rules.md](golden_rules.md). Référence ici l'ID de la règle.

- {{nom-erreur-récurrente}} → règle [R{{N}}](golden_rules.md#r{{n}}-{{nom-kebab}}) dans golden_rules.md.
