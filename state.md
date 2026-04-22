<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — state.md
════════════════════════════════════════════════════════════════════

RÔLE
  Où en est-on LÀ, MAINTENANT. Mémoire de travail du brain.
  Analogue cérébral : mémoire de travail / conscience de l'instant.
  C'est le fichier le plus lu et le plus écrit du brain.

QUAND LE LIRE
  Systématiquement à chaque INIT (juste après bios.md).

QUAND L'ÉCRIRE
  À CHAQUE RESTIT de sous-to-do.
  Aussi en cas d'interruption : noter "pause à phase X de sous-to-do Y.Y" avant de quitter.

STRUCTURE STRICTE
  1. Date + heure de dernière update
  2. Cycle + sous-to-do + phase courants
  3. Prochaine action concrète (1-2 lignes exécutables)
  4. Blockers / attentes externes
  5. 3 dernières décisions (pointeur vers decisions.md)
  6. 5 dernières sous-to-do terminées (résumé 1 ligne chacune)

RÈGLE CENTRALE
  ÉCRASEMENT À CHAQUE UPDATE (pas append). C'est l'état courant.
  Les détails vont dans decisions.md / learnings.md.
  state.md ne garde que l'essentiel pour redémarrer vite.

LONGUEUR CIBLE
  < 60 lignes. Si ça gonfle, c'est qu'on y met de l'historique (→ decisions/learnings).
════════════════════════════════════════════════════════════════════
-->

# State — État courant

## Dernière update
{{YYYY-MM-DD HH:MM}}

## Position dans le plan
- **Cycle** : {{CYCLE N — nom}}
- **Sous-to-do** : {{N.N — titre}}
- **Phase** : {{INIT | LECTURE | RUN | RESTIT | terminée → prête pour suivante}}

## Prochaine action concrète
{{1-2 lignes directement exécutables. Ex: "Créer bot/package.json avec deps playwright + dotenv + tsx"}}

## Blockers / attentes
- {{aucun | ex: attente validation user sur format naming}}

## Contexte à ne pas oublier pour la prochaine session
{{notes éphémères importantes pour reprendre — 3-5 lignes max. Ex: "Le serveur rankerfox X a daily limit jusqu'à 2026-04-23, éviter"}}

## 3 dernières décisions clés
1. {{YYYY-MM-DD - D-XXX - résumé 1 ligne}}
2. {{...}}
3. {{...}}

## Historique des 5 dernières sous-to-do terminées
- {{YYYY-MM-DD - Sous-to-do N.N - résultat en 1 ligne}}
- {{...}}
