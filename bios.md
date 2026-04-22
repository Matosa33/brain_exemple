<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — bios.md
════════════════════════════════════════════════════════════════════

RÔLE
  Point d'entrée UNIQUE du brain. Le premier fichier lu à chaque session.
  Analogue cérébral : tronc cérébral (orchestration basique, toujours actif).

QUAND LE LIRE
  EN TOUT PREMIER à chaque démarrage de session / cycle / sous-to-do.
  Ne JAMAIS sauter, même si on croit le connaître par cœur.

QUAND L'ÉCRIRE
  Rarement. Seulement si l'architecture du brain évolue :
  - Nouveau fichier ajouté
  - Changement d'ordre de lecture
  - Changement d'une interdiction catégorique projet

STRUCTURE STRICTE
  1. Projet en 1 phrase
  2. Arborescence brain/
  3. Ordre de lecture OBLIGATOIRE à chaque cycle
  4. Structure d'une sous-to-do (4 phases)
  5. Analogie neuroscience (mémo cognitif)
  6. Commandes principales du projet
  7. Interdictions catégoriques
  8. Pointeur vers la sous-to-do courante (via state.md)

RÈGLE CENTRALE
  DOIT ÊTRE SCANNABLE EN 30 SECONDES.
  Si le bios devient long, c'est que du contenu doit migrer :
    - Détails techniques → context.md
    - État courant → state.md
    - Règles détaillées → golden_rules.md

LONGUEUR CIBLE
  < 100 lignes.

ORDRE DE CONSTRUCTION
  bios.md doit être le DERNIER fichier créé au bootstrap du brain,
  car il référence tous les autres.
════════════════════════════════════════════════════════════════════
-->

# BIOS — Point d'entrée du brain

## Projet en 1 phrase
{{REMPLIR — ex: "Bot d'extraction SEMRush avec segmentation adaptative KD pour audit SEO"}}

## Arborescence brain/

```
brain/
├── bios.md                      ← CE FICHIER (orchestration)
├── state.md                     ← où on en est LÀ MAINTENANT
├── context.md                   ← QUOI + POURQUOI (figé)
├── glossary.md                  ← lexique du projet
├── golden_rules.md              ← règles absolues
├── erreur_a_ne_plus_faire.md    ← append-only, pièges à éviter
├── decisions.md                 ← journal ADR chronologique
├── learnings.md                 ← append-only, découvertes positives
└── to-do.md                     ← cycles atomiques INIT/LECTURE/RUN/RESTIT
```

## Ordre de lecture OBLIGATOIRE au début de chaque cycle

```
1. bios.md                     (ce fichier — rappel archi)
2. state.md                    (où on en est, quelle prochaine action)
3. context.md                  (quoi + pourquoi)
4. glossary.md                 (rafraîchir le vocabulaire)
5. golden_rules.md             (les invariants)
6. erreur_a_ne_plus_faire.md   (les pièges connus)
7. decisions.md                (les choix passés)
8. learnings.md                (les découvertes positives)
9. to-do.md                    (identifier sous-to-do courante)
```

## Structure d'une sous-to-do (cycle atomique)

| Phase | Action |
|-------|--------|
| **1. INIT** | Relire les 9 fichiers brain/ dans l'ordre ci-dessus. |
| **2. LECTURE** | Identifier les fichiers du projet à lire pour nano-comprendre cette sous-to-do **dans l'état actuel du code** (évolutif). |
| **3. RUN** | Exécuter (code + test manuel si applicable). |
| **4. RESTIT** | Update `state.md` + append si applicable à `erreur_a_ne_plus_faire.md`, `decisions.md`, `learnings.md` + coche dans `to-do.md`. |

Une sous-to-do n'est pas terminée tant que RESTIT n'est pas faite.

## Analogie cognitive (mémo)

| Fichier | Zone cérébrale analogue | Rôle |
|---------|-------------------------|------|
| bios | Tronc cérébral | Orchestration toujours active |
| state | Mémoire de travail | Conscience de l'instant |
| context | Mémoire épisodique | Quoi + pourquoi |
| glossary | Aire de Wernicke | Langage spécifique |
| golden_rules | Système limbique | Réflexes |
| erreurs | Amygdale | Évitement |
| decisions | Hippocampe | Mémorisation chronologique |
| learnings | Néocortex | Intégration positive |
| to-do | Cortex moteur préfrontal | Planification |

## Commandes principales (si projet technique)

{{REMPLIR — ex:}}
```bash
cd {{project_path}}
npm install                    # 1ère fois
cp .env.example .env           # puis remplir
npx tsx src/index.ts {{cmd}}   # run principal
```

## Interdictions catégoriques (non-négociables)

{{REMPLIR selon projet — exemples :}}
- Ne jamais sauter la phase INIT d'une sous-to-do
- Ne jamais sauter la phase RESTIT
- Ne jamais supprimer une ligne de decisions.md / learnings.md / erreur_a_ne_plus_faire.md
- Ne jamais commiter de credentials
- {{règle spécifique projet}}

## Démarrage immédiat

→ Voir **state.md** section "Prochaine action concrète".
