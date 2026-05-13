<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — glossary.md
════════════════════════════════════════════════════════════════════

RÔLE
  Lexique projet. Termes métier, acronymes, identifiants critiques,
  sélecteurs DOM, noms internes. Zone cérébrale : aire de Wernicke.

QUAND LIRE
  À l'INIT (étape 6). Scan rapide.
  Lecture deep quand on reprend le projet après long break.

QUAND ÉCRIRE
  Dès qu'un terme apparaît 2+ fois dans brain ou code et n'est pas trivial.
  Append-oriented (on ajoute, on supprime quasi jamais).

RÈGLES INTRANSIGEANTES
  R-GLO-1 : 1 entrée = 1 paragraphe court (2-5 lignes max).
            Format strict : **Terme** : définition + pertinence projet.
  R-GLO-2 : Choisir UNE convention au bootstrap (alphabétique OU thématique)
            et la TENIR. Pas de mix.
  R-GLO-3 : Critère pour entrée : tout terme dont l'absence de définition
            ferait perdre 5+ minutes à un nouvel arrivant ou agent IA.

ANTI-PATTERNS
  ❌ "FCR : Feed Conversion Ratio" sans contexte projet
     → Ajouter pourquoi c'est central ICI.
  ❌ Définition de 30 lignes
     → Si trop long, c'est un concept → context.md ou learnings.md.

SYNAPSES
  ⬇ DÉCLENCHE en sortie : aucun direct.
  ⬆ DÉCLENCHÉ en entrée :
    - Terme utilisé 2+ fois ailleurs
    - Nouveau jargon dans context.md ou code
  🔗 RÉFÉRENCÉ PAR : tous les autres fichiers (via jargon).

CHECKLIST PRÉ-ÉCRITURE
  □ Terme utilisé au moins 2 fois dans brain ou code ?
  □ Format **Terme** : ... respecté ?
  □ Convention (alpha/thématique) cohérente avec le reste ?

BUDGET DE LIGNES
  Pas de hard limit. Au-delà de 200 entrées, segmenter clairement par thème.

NE PAS METTRE ICI
  - Concepts qui demandent > 5 lignes → context.md
  - Décisions sur la nomenclature → decisions.md
════════════════════════════════════════════════════════════════════
-->

# GLOSSARY — Lexique du projet

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · **glossary** · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

> Convention choisie : {{alphabétique | thématique}}

## {{Thème 1 — ex: "Domaine métier"}}

**{{Terme}}** : définition courte. Pertinence pour CE projet.

**{{Terme}}** : ...

## {{Thème 2 — ex: "Infrastructure / Stack"}}

**{{Terme}}** : ...

## {{Thème 3 — ex: "Identifiants / clés / sélecteurs"}}

**{{Terme}}** : ...

## Acronymes courts fréquents

- **{{ACR}}** : {{développé}} — {{contexte projet}}
- **{{ACR}}** : ...
