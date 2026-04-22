<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — context.md
════════════════════════════════════════════════════════════════════

RÔLE
  Le QUOI + POURQUOI du projet. Savoir FIGÉ, ne bouge quasi jamais.
  Analogue cérébral : mémoire épisodique / cortex préfrontal.

QUAND LE LIRE
  À chaque INIT, mais scan rapide une fois assimilé.

QUAND L'ÉCRIRE
  Au démarrage du projet.
  Ensuite uniquement si le périmètre / l'intention change.

STRUCTURE STRICTE (à conserver)
  1. Pourquoi ce projet (intention, stakeholder, objectif)
  2. Périmètre (in-scope / out-of-scope)
  3. Contraintes techniques centrales
  4. Stack & architecture
  5. Inputs attendus (format, localisation)
  6. Outputs produits (format, localisation, naming)
  7. Références externes (docs, projets similaires)

NE PAS METTRE ICI
  - L'état courant                 → state.md
  - Les décisions chronologiques   → decisions.md
  - Les termes à définir           → glossary.md
  - Les apprentissages             → learnings.md

LONGUEUR CIBLE
  300-800 lignes max. Si plus, probablement mal segmenté.
════════════════════════════════════════════════════════════════════
-->

# Contexte — {{nom_du_projet}}

## Pourquoi ce projet

{{REMPLIR : intention originelle, qui le veut, pour quel usage final, quel livrable attendu}}

## Périmètre

### In-scope
- {{item 1}}
- {{item 2}}

### Out-of-scope (explicitement exclu)
- {{item 1 — pourquoi exclu}}
- {{item 2 — pourquoi exclu}}

## Contraintes techniques centrales

- {{contrainte 1 (ex. limite API 50k lignes/export)}}
- {{contrainte 2}}

## Stack & architecture

- **Langage** : {{ex. TypeScript ESM}}
- **Runtime** : {{ex. tsx / Node 20}}
- **Dépendances clés** : {{ex. Playwright, dotenv}}
- **Patterns** : {{ex. CLI + manifest resume-safety + stealth browser}}

## Input

{{Format, localisation et convention d'entrée. Ex. bot/sites.txt, 1 ligne = 1 domaine + flag optionnel}}

## Output

{{Format, localisation, naming convention. Ex. bot/exports/{domain}/{seq}_{domain}_{date}_{params}.csv + manifest JSON}}

## Références externes

- {{lien docs officielles}}
- {{projet similaire existant}}
- {{bot de référence à adapter}}
