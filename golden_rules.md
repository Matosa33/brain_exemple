<!--
════════════════════════════════════════════════════════════════════
CONSIGNES POUR CE FICHIER — golden_rules.md
════════════════════════════════════════════════════════════════════

RÔLE
  Règles absolues non-négociables à respecter en permanence.
  Analogue cérébral : réflexes / système limbique.

QUAND LE LIRE
  À chaque INIT. Doit être scannable en < 1 minute.

QUAND L'ÉCRIRE
  Rarement. Quand une règle absolue est identifiée et validée.

STRUCTURE STRICTE
  - Liste numérotée
  - 1 règle = 1 ligne ou paragraphe max 3 lignes
  - Format : **nom-de-règle** : règle impérative au présent.
  - Sous-bullet optionnel pour préciser pourquoi (1 ligne max).

CRITÈRES POUR UNE GOLDEN RULE
  Une règle mérite sa place ici si :
  - Sa violation cause une casse immédiate OU un bug silencieux grave
  - Elle s'applique à TOUS les cas du projet, sans exception métier
  - Elle n'est pas déductible du contexte métier — doit être explicitée

  Si une règle a des exceptions → elle va dans context.md, pas ici.
  Si une règle est "de bon sens général" → elle n'a pas besoin d'être ici.

RÈGLES PROCÉDURALES DU BRAIN (à conserver sur tout projet)
  1. Toujours démarrer par INIT (relire brain/ dans l'ordre de bios.md)
  2. Toujours terminer par RESTIT (update state + append erreurs/decisions/learnings)
  3. Append-only sur decisions.md, learnings.md, erreur_a_ne_plus_faire.md
  4. Écrasement complet de state.md à chaque update
  5. Une sous-to-do n'est pas done tant que RESTIT n'est pas faite
  6. Ne jamais commiter de credentials

LONGUEUR CIBLE
  15-30 règles max. Au-delà, c'est probablement du "nice to have" qui dilue les vraies règles.
════════════════════════════════════════════════════════════════════
-->

# Golden Rules — Règles absolues non-négociables

## Règles procédurales du brain (universelles)

1. **init-avant-run** : toujours démarrer un cycle par la phase INIT (relire brain/ dans l'ordre défini par bios.md).
2. **restit-avant-fermer** : une sous-to-do n'est terminée qu'après la phase RESTIT (state + erreurs + decisions + learnings + to-do).
3. **append-only-sur-historiques** : ne jamais supprimer de ligne dans decisions.md, learnings.md, erreur_a_ne_plus_faire.md.
4. **state-écrasé** : state.md est écrasé à chaque update, pas augmenté.
5. **no-credentials** : jamais de secrets / tokens / mots de passe commitées ni dans le brain ni dans le code.
6. **bios-toujours-lu** : même si tu penses connaître le bios par cœur, le relire à l'INIT.

## Règles projet-spécifiques

{{À COMPLÉTER — exemples ci-dessous à adapter ou remplacer}}

7. **{{nom-règle}}** : {{règle impérative}}.
   - *Pourquoi* : {{raison en 1 ligne}}
8. **{{nom-règle}}** : {{règle}}.
9. ...
