<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — context.md
════════════════════════════════════════════════════════════════════

RÔLE
  QUOI + POURQUOI du projet. Savoir FIGÉ, ne bouge quasi jamais.
  Zone cérébrale : mémoire épisodique.

QUAND LIRE
  À chaque INIT (étape 3). Scan rapide après assimilation initiale.
  Lecture profonde la 1ère fois ou si le périmètre projet change.

QUAND ÉCRIRE
  Au bootstrap du projet (rempli en premier).
  Ensuite UNIQUEMENT si le périmètre / l'intention change.
  PAS pour évolutions tactiques (ça va dans decisions.md).

RÈGLES INTRANSIGEANTES
  R-CTX-1 : Ce fichier est FIGÉ. Une modification = une décision majeure
            (doit être justifiée par un D-XXX dans decisions.md).
  R-CTX-2 : Pas d'état courant ici (→ state.md).
            Pas de décisions chronologiques (→ decisions.md).
            Pas de vocabulaire (→ glossary.md).
            Pas d'inventaire fichier (→ inventory.md).
  R-CTX-3 : Out-of-scope DOIT être explicité, pas seulement implicite.
            "Pourquoi exclu" obligatoire pour chaque ligne out-of-scope.

ANTI-PATTERNS
  ❌ Décrire la stack en 200 lignes "pour le futur"
     → Mettre l'essentiel ; les détails évolutifs vont dans inventory.md.
  ❌ Mettre les noms de modules / fichiers projet ici
     → Va dans inventory.md (qui peut évoluer sans dérégler le périmètre).
  ❌ Mettre "objectif business actuel" / "deadline en cours"
     → state.md ou to-do.md.

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Si nouveau terme métier → glossary.md
    - Si pivot majeur de périmètre → entry D-XXX dans decisions.md (justifiant la modification)
  ⬆ DÉCLENCHÉ en entrée :
    - Périmètre projet change (rarissime)
    - Nouveau stakeholder, nouveau livrable attendu
  🔗 RÉFÉRENCÉ PAR : bios.md, to-do.md (LECTURE), inventory.md.

CHECKLIST PRÉ-ÉCRITURE
  □ Le changement est-il vraiment un changement de périmètre ?
  □ Si oui, ai-je créé D-XXX dans decisions.md pour le justifier ?
  □ Out-of-scope : chaque ligne a-t-elle son "pourquoi exclu" ?

BUDGET DE LIGNES
  Cible : 100-300 lignes. Hard limit : 500.
  Au-delà → segmenter en sous-sections claires.

NE PAS METTRE ICI
  - État courant → state.md
  - Décisions chronologiques → decisions.md
  - Vocabulaire → glossary.md
  - Inventaire fichiers projet → inventory.md
  - Règles absolues → golden_rules.md
  - Plan d'action → to-do.md
════════════════════════════════════════════════════════════════════
-->

# CONTEXTE — {{nom_du_projet}}

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · **context** · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

## Pourquoi ce projet

{{REMPLIR : intention originelle, qui le veut, pour quel usage final, quel livrable attendu. 5-15 lignes.}}

## Périmètre

### In-scope
- {{item 1}}
- {{item 2}}
- {{item 3}}

### Out-of-scope (explicitement exclu — POURQUOI obligatoire)
- {{item 1}} — *Pourquoi exclu : {{raison}}*
- {{item 2}} — *Pourquoi exclu : {{raison}}*

## Contraintes techniques centrales

- {{contrainte 1 (ex: budget X, limite API Y, deadline Z)}}
- {{contrainte 2}}

## Stack & architecture (haut niveau)

- **Langage** : {{ex: Python 3.12 / TypeScript ESM}}
- **Runtime** : {{ex: tsx / Node 20 / uvicorn}}
- **Dépendances clés** : {{ex: Playwright, dotenv, DuckDB}}
- **Pattern principal** : {{ex: CLI + manifest resume-safety / event sourcing / 4-layer ELT}}

> Pour l'inventaire détaillé des fichiers/dossiers → [inventory.md](inventory.md).

## Input

{{Format, localisation, convention d'entrée. Ex: `_raw/*.xlsx`, 1 fichier = 1 batch.}}

## Output

{{Format, localisation, naming. Ex: `data/warehouse/*.parquet` + DuckDB `data/main.duckdb`.}}

## Références externes

- {{lien docs officielles}}
- {{projet similaire / prédécesseur}}
- {{API / library externe}}

## Stakeholders

- **Owner** : {{nom + rôle}}
- **Utilisateurs finaux** : {{qui ?}}
- **Dépendances équipes** : {{si applicable}}
