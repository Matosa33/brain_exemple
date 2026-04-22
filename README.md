# brain_exemple

> Template réutilisable de **« cerveau de projet »** — une mémoire persistante structurée pour organiser tout projet technique (dev, recherche, data, audit, IA-assisté...).

## Le problème

Quand tu reprends un projet après une pause (1 semaine, 1 mois, 6 mois), ou que tu collabores avec un agent IA (Claude Code, Cursor, Copilot, etc.), ou qu'un collègue arrive sur le projet — la même question revient :

> *« Bon, on en était où déjà ? Pourquoi on a fait ce choix ? Quelles erreurs on a déjà commises ? »*

Sans mémoire externe structurée, on perd du temps, on refait les mêmes erreurs, et on oublie pourquoi telle décision a été prise.

## La solution : un `brain/` structuré comme un cerveau

Ce template propose **9 fichiers** calqués sur les fonctions du cerveau, chacun avec un rôle unique et des consignes claires sur **quand le lire**, **quand l'écrire**, et **la structure à respecter**.

| Fichier | Analogue cérébral | Rôle |
|---------|-------------------|------|
| `bios.md` | Tronc cérébral | Point d'entrée — orchestration, ordre de lecture |
| `state.md` | Mémoire de travail | Où on en est **LÀ, MAINTENANT** |
| `context.md` | Mémoire épisodique | QUOI + POURQUOI du projet (figé) |
| `glossary.md` | Aire de Wernicke | Lexique spécifique au projet |
| `golden_rules.md` | Système limbique / réflexes | Règles absolues non-négociables |
| `erreur_a_ne_plus_faire.md` | Amygdale | Pièges historiques à ne plus jamais retomber dedans |
| `decisions.md` | Hippocampe | Journal chronologique des décisions (ADR-like) |
| `learnings.md` | Néocortex | Découvertes positives accumulées |
| `to-do.md` | Cortex moteur préfrontal | Plan d'action cyclique atomique |

## Le cycle atomique d'une tâche

Chaque sous-tâche suit **4 phases obligatoires** :

```
INIT    → relire les 9 fichiers brain/ dans l'ordre défini par bios.md
LECTURE → identifier les fichiers du projet à lire pour nano-comprendre
          cette sous-tâche, dans l'état actuel du code (évolutif)
RUN     → exécuter
RESTIT  → mettre à jour state.md + append erreurs/decisions/learnings
          + cocher la sous-tâche
```

Une sous-tâche **n'est pas terminée tant que RESTIT n'est pas faite**.

## Utilisation

1. **Clone ou copie** ce dossier à la racine de ton projet
2. **Renomme-le en `brain/`**
3. **Lis les commentaires `<!-- CONSIGNES -->` en tête de chaque fichier** — ils expliquent exactement comment remplir et maintenir le fichier
4. **Remplis dans cet ordre** :
   1. `glossary.md` — le vocabulaire
   2. `context.md` — le pourquoi / quoi
   3. `decisions.md` — les choix déjà faits
   4. `golden_rules.md` — les invariants
   5. `erreur_a_ne_plus_faire.md` — les pièges connus
   6. `learnings.md` — vide au début
   7. `to-do.md` — le plan
   8. `state.md` — l'état initial
   9. `bios.md` — **EN DERNIER** (il référence tous les autres)
5. **À chaque session de travail** : commence par lire `bios.md`, puis suis l'ordre qu'il dicte

## Principes de maintenance

| Fichier | Règle |
|---------|-------|
| `decisions.md` | **Append-only** — ne jamais supprimer. Superseded by D-YYY si obsolète. |
| `learnings.md` | **Append-only** |
| `erreur_a_ne_plus_faire.md` | **Append-only** |
| `state.md` | **Écrasement complet** à chaque update — c'est l'état courant, pas l'historique |
| Tous les autres | Évolution naturelle selon les besoins |

## Pourquoi ça marche

- **Zéro perte de contexte** : un agent IA (ou un humain) qui démarre à froid reprend à 100% en ~5-10 min de lecture
- **Zéro répétition d'erreurs** : le fichier `erreur_a_ne_plus_faire.md` est scanné à chaque INIT
- **Traçabilité totale** des décisions avec ID stable (D-001, D-002...) → tu peux toujours répondre à *« pourquoi on a fait ça ? »*
- **Séparation figé / évolutif / append-only** : chaque fichier a un type clair, on ne mélange pas
- **Compatible humains ET agents IA** : les consignes en tête de chaque fichier sont explicites, rien à deviner

## Inspiration

Cette structure est née de l'itération pratique sur des projets réels assistés par Claude Code (Anthropic). L'analogie neuroscience n'est pas gratuite : chaque fichier correspond à une fonction cognitive distincte, ce qui garantit qu'on ne confond pas les rôles (savoir figé vs évolutif vs append-only).

## Contribuer / suggestions

Fork bienvenu. Si tu trouves un rôle manquant, une ambiguïté, un meilleur ordre de lecture, PR ou issue. L'idée n'est pas de figer mais d'affiner.

## Licence

MIT — utilise, modifie, partage librement.
