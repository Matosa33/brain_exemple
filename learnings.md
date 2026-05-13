<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — learnings.md
════════════════════════════════════════════════════════════════════

RÔLE
  Découvertes POSITIVES accumulées. Patterns qui marchent.
  Zone cérébrale : néocortex (intégration de nouveaux savoirs).

QUAND LIRE
  À l'INIT (étape 10) via INDEX en tête, par thème.
  Section `## Méta-brain` à lire séparément (méta-cognition).

QUAND ÉCRIRE
  Dès qu'une découverte non-triviale est faite. Append-only.

RÈGLES INTRANSIGEANTES
  R-LRN-1 : APPEND-ONLY (R3). Jamais supprimer une ligne.
  R-LRN-2 : ORGANISATION PAR THÈME (sections ##), pas chronologique.
            Au sein d'un thème, append en bas.
            (Cas réel : 587 lignes chronologiques = ingérables.)
  R-LRN-3 : Format strict :
            - **nom-learning-kebab-case** : description (1-3 lignes).
              Contexte d'application + où l'utiliser. Référence aux IDs (D-XXX, errors) si pertinent.
  R-LRN-4 : Section `## Méta-brain` OBLIGATOIRE et RÉSERVÉE aux learnings
            sur le brain lui-même (R11). Cross-ref vers brain_evolution.md.
  R-LRN-5 : INDEX EN TÊTE par thème (1 ligne par thème + count).
            Permet la lecture ciblée.

DIFFÉRENCE AVEC decisions.md
  - decisions : choix volontaire entre alternatives
  - learnings : découverte factuelle (pas un choix, une observation)

DIFFÉRENCE AVEC errors.md
  - errors : ce qu'il NE FAUT PAS faire (signal négatif d'évitement)
  - learnings : ce qui FONCTIONNE bien (signal positif d'intégration)

ANTI-PATTERNS
  ❌ Append chronologique sans thématique
     → File devient illisible (cas réel : 587 lignes).
  ❌ Description vague "X marche bien"
     → Préciser CONTEXTE, COMMENT, OÙ RÉAPPLIQUER.
  ❌ Mettre un learning dans state.md
     → state.md référence par ID, le détail va ici.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Pattern méta-brain → cross-ref obligatoire vers brain_evolution.md
    - Si pattern consolidé → may justify nouvelle règle dans golden_rules.md
  ⬆ DÉCLENCHÉ en entrée :
    - Découverte positive pendant RUN ou VALIDATION
    - RESTIT R11 (brain a appris sur lui-même)
    - Lecture de errors.md révèle son inverse positif
  🔗 RÉFÉRENCÉ PAR : decisions.md (preuve), errors.md (l'inverse),
                     state.md (dernier méta-brain), brain_evolution.md.

CHECKLIST PRÉ-ÉCRITURE
  □ Thème identifié (section ## existante ou nouvelle) ?
  □ Format **nom-kebab-case** : description avec contexte d'application ?
  □ Si learning méta-brain → ajouté DANS `## Méta-brain` + cross-ref vers brain_evolution.md ?
  □ INDEX en tête mis à jour ?

BUDGET DE LIGNES
  Pas de hard limit. Au-delà de 400 lignes, segmenter en plusieurs fichiers
  par thème (ex: `learnings_data.md`, `learnings_process.md`) — décision méta
  via ADR si on en arrive là.
════════════════════════════════════════════════════════════════════
-->

# LEARNINGS — Découvertes positives

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · **learnings** · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

---

## 📑 INDEX par thème

> Mis à jour à chaque ajout.

- **{{Thème 1 — ex: "Patterns d'architecture"}}** ({{N}} entries)
- **{{Thème 2 — ex: "Outils / APIs"}}** ({{N}} entries)
- **{{Thème 3 — ex: "Process & discipline"}}** ({{N}} entries)
- **Méta-brain** ({{N}} entries) — voir aussi [brain_evolution.md](brain_evolution.md)

---

## {{Thème 1}}

- **{{nom-learning-kebab-case}}** : description (1-3 lignes). Contexte d'application + où l'utiliser. Cross-ref D-XXX ou error si pertinent.
- **{{...}}** : ...

## {{Thème 2}}

- **{{...}}** : ...

## {{Thème 3}}

- **{{...}}** : ...

---

## 🧠 Méta-brain (learnings sur le brain lui-même — R11)

> Ce que le brain a appris SUR LUI-MÊME au fil de l'expérience.
> Voir aussi [brain_evolution.md](brain_evolution.md) pour le timeline.

- **{{nom-meta-learning}}** : ce que le brain a découvert (sur sa structure, ses règles, son hygiène, sa plasticité). Lien vers brain_evolution.md ligne YYYY-MM-DD si applicable.
- **{{...}}** : ...
