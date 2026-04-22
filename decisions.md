<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — decisions.md
════════════════════════════════════════════════════════════════════

RÔLE
  Journal chronologique des décisions architecturales ou stratégiques.
  Type ADR (Architecture Decision Records) simplifié.
  Analogue cérébral : hippocampe (mémorisation chronologique).

QUAND LE LIRE
  À chaque INIT, scan rapide pour rafraîchir les décisions récentes.
  En profondeur quand on se demande "pourquoi on a fait ça ?".

QUAND L'ÉCRIRE
  À chaque décision non-triviale (choix architectural, design, scope, outils).
  APPEND-ONLY. Si une décision devient obsolète, créer une nouvelle
  décision qui la supersede — ne pas réécrire l'ancienne.

STRUCTURE STRICTE PAR ENTRÉE
  ### D-XXX — {{YYYY-MM-DD}} — {{Titre court}}
  **Contexte** : 1-2 lignes (le problème qui se posait)
  **Décision** : ce qui a été choisi (1 phrase claire)
  **Alternatives rejetées** :
  - {{alt 1}} — raison du rejet
  - {{alt 2}} — raison du rejet
  **Conséquences** : impact concret sur le projet
  **Status** : active | superseded by D-YYY | obsolete

NUMÉROTATION
  D-001, D-002, ... incrémental strict. Ne jamais réutiliser un ID.

CRITÈRE POUR UNE ENTRÉE
  - Décision qui affecte l'architecture ou le comportement du système
  - Choix fait entre 2+ alternatives valides
  - Décision dont quelqu'un pourrait plus tard demander "pourquoi ?"
  - PAS : choix triviaux, renommages, refactors locaux
════════════════════════════════════════════════════════════════════
-->

# Decisions — Journal chronologique

## Format d'entrée
```
### D-XXX — YYYY-MM-DD — Titre court
**Contexte** : ...
**Décision** : ...
**Alternatives rejetées** :
- ... — raison
**Conséquences** : ...
**Status** : active | superseded by D-YYY | obsolete
```

---

### D-001 — {{YYYY-MM-DD}} — Exemple (à remplacer ou supprimer)

**Contexte** : pourquoi cette décision s'est posée (le problème à résoudre)
**Décision** : ce qui a été retenu
**Alternatives rejetées** :
- {{alternative A}} — raison du rejet
- {{alternative B}} — raison du rejet
**Conséquences** : impact concret (temps, scope, risques, contraintes futures)
**Status** : active
