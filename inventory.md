<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — inventory.md
════════════════════════════════════════════════════════════════════

RÔLE
  Carte structurelle du projet. Chaque dossier/fichier important listé
  avec son rôle. Le brain projette ainsi son territoire sur la réalité.
  Zone cérébrale : carte topographique (conscience spatiale).

QUAND LIRE
  À chaque INIT (étape 4). Croiser avec `ls -R` du repo (R1).
  Si un chemin du `ls -R` n'est pas ici → STOP, update inventory AVANT de continuer.

QUAND ÉCRIRE
  - Au bootstrap (rempli depuis ls -R initial)
  - À chaque INIT si découverte (R1)
  - À chaque RESTIT si nouveau fichier projet créé (R10)

RÈGLES INTRANSIGEANTES
  R-INV-1 : SYNC OBLIGATOIRE à chaque INIT (R1). Diff `ls -R` actuel vs
            inventory.md → ajouter les nouveaux paths.
  R-INV-2 : SYNC OBLIGATOIRE à chaque RESTIT (R10). Si fichier projet
            créé/déplacé/supprimé pendant RUN → reflecté ici.
  R-INV-3 : Format strict : tree visuel + table de description par dossier.
            Chaque dossier listé avec son rôle (1 phrase) + fichiers clés.
  R-INV-4 : Ne PAS lister chaque fichier individuel d'un dossier banal
            (ex: tous les .test.ts). Lister le dossier + pattern + count.
  R-INV-5 : Append-friendly. Si un dossier disparaît, le tagguer `[removed YYYY-MM-DD]`
            au lieu de le supprimer (traçabilité).

ANTI-PATTERNS
  ❌ Ignorer un dossier "qu'on n'utilise plus" (cas documenté : dbt/ ignoré 3 semaines)
     → Lister + tagguer son statut (active / dormant / deprecated).
  ❌ Lister 200 fichiers individuels d'un dossier de tests
     → Pattern + count suffit.
  ❌ Description vague "utils/"
     → Préciser quoi exactement (helpers de quoi ? pour qui ?).

SYNAPSES
  ⬇ DÉCLENCHE en sortie :
    - Découverte de fichier "perdu" → may révéler antipattern dans errors.md
    - Structure inattendue → may justify ADR dans decisions.md
  ⬆ DÉCLENCHÉ en entrée :
    - R1 (INIT : `ls -R` du repo)
    - R10 (RESTIT : découverte pendant RUN)
    - Refactor majeur du code projet
  🔗 RÉFÉRENCÉ PAR : golden_rules.md R1/R10, to-do.md (LECTURE),
                     context.md (stack haut-niveau pointe ici pour détail).

CHECKLIST PRÉ-ÉCRITURE
  □ Diff entre `ls -R` et inventory.md effectué ?
  □ Nouveaux paths ajoutés avec rôle (1 phrase) ?
  □ Paths disparus tagués [removed] (pas supprimés) ?
  □ Pattern/count utilisé pour dossiers banals ?

BUDGET DE LIGNES
  Cible : < 300 lignes. Au-delà : c'est qu'on liste trop fin (utiliser
  patterns + counts plutôt qu'énumération exhaustive).
════════════════════════════════════════════════════════════════════
-->

# INVENTORY — Carte structurelle du projet

> 🧠 **Brain map** : [bios](bios.md) · [state](state.md) · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · **inventory** · [evolution](brain_evolution.md) · [_archive](_archive/)

> **Sync obligatoire** : à chaque INIT, exécuter `ls -R` du repo et croiser avec ce fichier (R1).
> Tout chemin présent dans `ls -R` doit apparaître ici. Tout chemin tagué `[removed]` reste pour traçabilité.

## Tree (haut niveau)

```
{{nom_projet}}/
├── {{folder_1}}/                 ← {{rôle 1 phrase}}
├── {{folder_2}}/                 ← {{rôle 1 phrase}}
├── {{folder_3}}/                 ← {{rôle 1 phrase}}
├── brain/                        ← cerveau du projet (CE répertoire)
├── docs/                         ← documentation humaine
├── tests/                        ← tests automatisés
├── {{config files}}              ← {{ex: package.json, pyproject.toml, .env.example}}
└── README.md                     ← entrée projet
```

## Description par dossier

### `{{folder_1}}/` — {{rôle}}
- **Statut** : active | dormant | deprecated
- **Fichiers clés** :
  - `{{path/file_1}}` — {{rôle}}
  - `{{path/file_2}}` — {{rôle}}
- **Pattern banal** : `**/*.{{ext}}` ({{count}} fichiers) — {{rôle macro}}
- **Notes** : {{contraintes / dépendances}}

### `{{folder_2}}/` — {{rôle}}
- **Statut** :
- **Fichiers clés** :
- **Notes** :

### `brain/` — cerveau du projet
- **Statut** : active (template v2)
- **Fichiers** : voir [bios.md](bios.md) arborescence
- **Notes** : modification gouvernée par [golden_rules.md](golden_rules.md) (R1-R12 + projet).

### `docs/` — documentation humaine
- **Statut** :
- **Fichiers clés** :

### `tests/` — tests automatisés
- **Statut** :
- **Pattern** :

---

## Paths spéciaux / hors-arborescence

> Fichiers/dossiers en dehors du repo principal mais référencés par le projet.

- `{{path absolu ou externe}}` — {{rôle}} — {{statut}}

---

## Historique des changements de structure

> Append-only. Refactor majeur, déplacements, suppressions logiques.

- {{YYYY-MM-DD}} : {{changement structurel}} (cross-ref D-XXX si applicable)
- {{YYYY-MM-DD}} : {{...}}
