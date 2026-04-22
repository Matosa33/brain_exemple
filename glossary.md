<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — glossary.md
════════════════════════════════════════════════════════════════════

RÔLE
  Lexique du projet. Définit TOUS les termes métier, acronymes,
  sélecteurs DOM critiques, identifiants magiques, noms internes.
  Analogue cérébral : aire de Wernicke (compréhension du langage spécifique).

QUAND LE LIRE
  À chaque INIT. Scan rapide pour rafraîchir le vocabulaire.
  En profondeur quand on reprend le projet à froid.

QUAND L'ÉCRIRE
  Dès qu'un terme spécifique est utilisé 2+ fois dans le brain ou le code.
  Append-oriented (on ajoute, on ne supprime quasi jamais).

STRUCTURE STRICTE
  - 1 entrée = 1 paragraphe court (2-5 lignes)
  - Format :
      **Terme** : définition + pourquoi c'est important dans ce projet spécifiquement.
  - Regroupement : par thème (sections ##) OU par ordre alphabétique.
    Choisir UNE convention au début du projet et la tenir.

CRITÈRE POUR UNE ENTRÉE
  - Terme acronyme (KD, ADR, E2E...)
  - Concept métier spécifique au domaine
  - Nom interne (Business vs Furu, sem.*.server.click...)
  - Sélecteur DOM / API endpoint critique
  - Tout terme dont l'absence de définition fait perdre 5+ minutes à un nouvel arrivant
════════════════════════════════════════════════════════════════════
-->

# Glossary — Lexique du projet

> Convention choisie : {{alphabétique | thématique}}

## {{Thème 1 — ex. "Domaine métier"}}

**{{Terme}}** : définition en 2-5 lignes. Contexte projet.

**{{Terme}}** : ...

## {{Thème 2 — ex. "Infrastructure technique"}}

**{{Terme}}** : ...

## {{Thème 3 — ex. "Sélecteurs DOM / APIs"}}

**{{Terme}}** : ...
