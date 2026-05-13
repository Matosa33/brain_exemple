<!--
════════════════════════════════════════════════════════════════════
CONSIGNES INTRANSIGEANTES — state.md
════════════════════════════════════════════════════════════════════

RÔLE
  Où en est-on MAINTENANT. Mémoire de travail du brain.
  Zone cérébrale : conscience de l'instant.
  Fichier le PLUS lu et le PLUS écrit du brain.

QUAND LIRE — DEEP READ
  À chaque INIT, juste après bios.md. À chaque interruption de session.

QUAND ÉCRIRE — OVERWRITE STRICT
  À CHAQUE RESTIT de sous-to-do.
  Aussi en cas d'interruption : noter "pause à phase X de sous-to-do Y.Y" avant de quitter.

RÈGLES INTRANSIGEANTES
  R-STATE-1 : OVERWRITE COMPLET, jamais append. Le nouveau contenu remplace
              ENTIÈREMENT l'ancien. Pas de "Précédente update —", pas de
              "Dernière update suivante", pas de "Historique des updates ci-dessous".
  R-STATE-2 : Avant write, SCAN l'ancien contenu et MIGRE :
              - Décisions importantes → entry D-XXX dans decisions.md
              - Learnings → entry dans learnings.md (section thématique)
              - Bilan de cycle → snapshot dans _archive/state_snapshots/state_YYYY-MM-DD.md
              PUIS effacer puis réécrire vide depuis le template.
  R-STATE-3 : Aucune date antérieure à AUJOURD'HUI ne doit apparaître dans le
              contenu écrit. Si "2026-05-12 — ..." apparaît alors qu'on est le
              2026-05-13 → append déguisé détecté → VIOLATION.
  R-STATE-4 : Si le fichier dépasse 80 lignes, c'est qu'on a échoué R-STATE-2.
              STOP, restructure : extraire AVANT de réécrire.
  R-STATE-5 : Toute référence à une décision/learning/erreur DOIT être un ID
              (D-XXX, L-XXX, nom-kebab-case), pas le contenu redupliqué.

ANTI-PATTERNS (drift réels observés)
  ❌ Ouvrir avec "## Dernière update YYYY-MM-DD" PUIS "## Précédente update — YYYY-MM-DD"
     (Cas réel : state.md ballooned à 711 lignes via ce pattern, accumulant 6 mois d'updates)
  ❌ Mettre une décision détaillée ici (ex: "On a choisi X car coût plus faible — alternatives Y, Z rejetées")
     → Ça va dans decisions.md (entrée D-XXX). Ici : juste référence "D-XXX titre court".
  ❌ Mettre un bilan post-cycle de 50 lignes ("On a appris que ...")
     → Ça va dans learnings.md.
  ❌ Lister 8 cycles passés "pour contexte" : pollution de la mémoire de travail.
     → Snapshot dans _archive/state_snapshots/.
  ❌ Recopier le contenu de la sous-to-do : référencer son ID seulement.

SYNAPSES (rétro-propagation)
  ⬇ DÉCLENCHE en sortie :
    - Migration de contenu ancien → decisions.md / learnings.md / _archive/state_snapshots/
    - Snapshot _archive/state_snapshots/state_YYYY-MM-DD.md avant write majeur
    - Si "blocker" apparaît → may trigger entry dans erreur_a_ne_plus_faire.md
  ⬆ DÉCLENCHÉ en entrée :
    - Fin RESTIT de chaque sous-to-do
    - Interruption session (note "pause à phase X de N.N")
    - Bump manuel si projet pivote
  🔗 RÉFÉRENCÉ PAR : bios.md (étape immédiate), to-do.md (pointer sous-to-do courante).

CHECKLIST PRÉ-ÉCRITURE
  □ Ai-je relu l'ancien state.md en entier ?
  □ Ai-je extrait ce qui mérite migration vers decisions / learnings / _archive ?
  □ Le nouveau contenu fait-il < 60 lignes ?
  □ Aucune section "Précédente update" / "Historique" en bas ?
  □ Aucune date antérieure à aujourd'hui n'apparaît dans le corps ?
  □ Les références à decisions/learnings sont par ID, pas redupliquées ?

BUDGET DE LIGNES
  Cible : < 60 lignes (corps visible). Hard limit : 90.
  Dépassement = STOP, restructure obligatoire.

NE PAS METTRE ICI
  - Décisions détaillées → decisions.md (juste ID en référence)
  - Learnings détaillés → learnings.md (juste ID)
  - Anciens états → _archive/state_snapshots/
  - Plan d'action long → to-do.md (sous-to-do courante)
  - Vocabulaire → glossary.md
  - Règles → golden_rules.md
════════════════════════════════════════════════════════════════════
-->

# STATE — État courant

> 🧠 **Brain map** : [bios](bios.md) · **state** · [context](context.md) · [glossary](glossary.md) · [golden_rules](golden_rules.md) · [errors](erreur_a_ne_plus_faire.md) · [decisions](decisions.md) · [learnings](learnings.md) · [to-do](to-do.md) · [method](method.md) · [inventory](inventory.md) · [evolution](brain_evolution.md) · [_archive](_archive/)

## 🕐 Last update
{{YYYY-MM-DD HH:MM}}

## 🎯 Objectif central (condition de fin du projet)
> {{1 phrase mesurable : à quoi reconnaîtra-t-on que le projet est "fini" ?}}

## 📍 Position dans le plan
- **Cycle actif** : {{CYCLE N — nom court}}
- **Sous-to-do** : {{N.N — titre}}
- **Phase** : {{INIT | LECTURE | RUN | VALIDATION | RESTIT}}

## ▶ Prochaine action concrète (1-2 lignes exécutables)
{{ex: "Créer src/parser/header_extractor.ts qui lit row 0 et retourne les noms de colonnes valides."}}

## 🚧 Blockers / attentes
- {{aucun | ex: "attente validation user sur format de sortie"}}

## 📌 Contexte éphémère (3-5 lignes max)
{{Notes pour la prochaine session. Ce qui n'a sa place nulle part ailleurs.
Si > 5 lignes : probablement à migrer vers decisions/learnings/inventory.}}

## 🔗 Hooks vers autres fichiers brain
- **3 dernières décisions** (voir [decisions.md](decisions.md)) :
  1. {{D-XXX — titre court}}
  2. {{D-XXX — ...}}
  3. {{D-XXX — ...}}
- **Dernier learning méta-brain** (voir [learnings.md](learnings.md) `## Méta-brain`) :
  - {{nom-kebab-case | aucun}}
- **Dernier piège 🔴** (voir [erreur_a_ne_plus_faire.md](erreur_a_ne_plus_faire.md)) :
  - {{nom-kebab-case | aucun}}
- **Dernière découverte projet** (voir [inventory.md](inventory.md)) :
  - {{path/découvert | aucun}}

## 📋 5 dernières sous-to-do terminées
- {{YYYY-MM-DD — N.N — résultat 1 ligne}}
- {{YYYY-MM-DD — ...}}
- {{YYYY-MM-DD — ...}}
- {{YYYY-MM-DD — ...}}
- {{YYYY-MM-DD — ...}}

---

> Pour décider la prochaine action : [`to-do.md`](to-do.md) (sous-to-do courante)
> Pour les invariants : [`golden_rules.md`](golden_rules.md)
> Pour éviter les pièges : [`erreur_a_ne_plus_faire.md`](erreur_a_ne_plus_faire.md) (🔴 d'abord)
