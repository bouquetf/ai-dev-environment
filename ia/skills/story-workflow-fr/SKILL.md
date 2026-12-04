---
name: story-workflow-fr
description: >-
  Pilote une story de bout en bout dans un worktree dédié : découpage avec tasks-fr,
  exécution séquentielle des tâches, validations utilisateur et préparation d'une pull request.
---

# Workflow de réalisation d'une story (Français)

## Objectif

Prendre un identifiant de story et orchestrer son découpage, son implémentation et sa livraison dans une branche et un worktree dédiés, avec des pauses explicites pour les décisions, validations et actions qui reviennent à l'utilisateur.

## Utilisation

Fournir un seul identifiant de story, par exemple `1`, `story-004` ou `004` :

> Lis `ia/skills/story-workflow-fr/SKILL.md` et réalise la story `004`.

Normaliser l'identifiant sur trois chiffres (`1` → `001`). La story source est `docs/stories/<id>/story.md`.

## Règles impératives

- Lire et suivre `ia/skills/tasks-fr/SKILL.md` pour le découpage et `ia/skills/commit-message/SKILL.md` pour les messages de commit. `CONTRIBUTING.md` reste la source de vérité pour les commits.
- Garder tous les changements de la story dans son worktree et sa branche. Ne pas conclure qu'une session liée à un autre projet est incapable d'y travailler avant d'avoir vérifié le ciblage MCP décrit ci-dessous.
- Ne jamais incorporer, écraser, committer ou supprimer des changements préexistants de l'utilisateur. Ne jamais utiliser `git add -A`, `git add .`, de commande Git destructive ou une suppression forcée du worktree.
- Traiter chaque tâche dans l'ordre. Ne renommer `task-YYY.md` en `task-YYY-done.md` (et ses fichiers associés) qu'après réussite de ses critères de tests.
- S'arrêter et demander l'intervention de l'utilisateur si `questions.md` existe, si une décision est bloquante, si un test échoue sans résolution sûre, ou si une opération Git/PR n'est pas possible sans risque.
- Après une tâche réussie, présenter les tests et changements et inviter l'utilisateur à tester le résultat. Attendre son retour avant de passer à la tâche suivante.
- Ne jamais supprimer le worktree avant que la pull request soit confirmée comme fusionnée. Une demande de révision, un commit ou un push ne signifie pas que la PR est intégrée.

## Cibler un worktree ouvert via MCP IntelliJ

Une session peut piloter un worktree déjà ouvert dans une autre fenêtre IntelliJ IDEA si les outils MCP IntelliJ permettent de choisir le projet. Ne pas supposer que le projet de l'éditeur actif est automatiquement la cible :

1. Pour chaque appel MCP IntelliJ, fournir dans `projectPath` le chemin absolu exact du worktree dédié. Pour les appels de terminal, fournir également ce projet et exécuter les commandes depuis ce répertoire ou cibler explicitement le dépôt (par exemple `git -C <chemin-du-worktree>`). Ne jamais se fier au répertoire courant implicite.
2. Avant toute modification, vérifier l'état Git avec ce même `projectPath` et confirmer la branche attendue ainsi que l'état connu du worktree. Réutiliser exactement ce chemin pour les recherches, lectures, modifications, builds, tests et opérations Git ; contrôler à nouveau l'état Git après les changements.
3. Si l'outil ne peut pas sélectionner ce projet, si la branche retournée ne correspond pas ou si l'état Git révèle des changements inattendus, ne rien modifier. Demander à l'utilisateur d'ouvrir ou de reprendre une session depuis le worktree exact, puis attendre.

## Étape 1 — Vérifier l'entrée et préparer le worktree

1. Valider et normaliser l'identifiant ; vérifier que `docs/stories/<id>/story.md` existe.
2. Identifier la branche principale à partir de la référence distante par défaut (`origin/HEAD`) ou des références de branche disponibles. Ne pas deviner : demander à l'utilisateur si plusieurs candidates sont plausibles ou si aucune n'est déterminable.
3. Créer un slug court à partir du titre et vérifier la branche `story/<id>-<slug>` ainsi que le répertoire de worktree proposé, par exemple `../diapofap-story-<id>`. S'ils existent déjà, ne rien écraser ; demander s'il faut reprendre ce worktree ou choisir un autre nom. Le motif `story/<id>-<slug>` permet à `commit-message` d'identifier la story.
4. Vérifier l'état Git du worktree d'origine. S'il contient des changements locaux, les laisser strictement intacts et expliquer qu'ils ne seront pas transférés dans le nouveau worktree. Ne jamais les inclure dans les commits de la story.
5. Créer le worktree à partir de la branche principale avec une nouvelle branche dédiée, par exemple :

   ```text
   git worktree add <chemin-du-worktree> -b story/<id>-<slug> <branche-principale>
   ```

   Avant de poursuivre, confirmer le chemin, la branche et le `HEAD` de base. Si la création échoue, ne pas tenter de supprimer ou réutiliser de force une branche ou un worktree existant ; expliquer le blocage et demander quoi faire.
6. Ouvrir le worktree dédié comme projet dans une nouvelle fenêtre IntelliJ IDEA, sans remplacer le projet d'origine. Après ouverture, appliquer la procédure « Cibler un worktree ouvert via MCP IntelliJ » : si le ciblage et ses vérifications réussissent, la session courante peut continuer sans être déplacée. Si l'ouverture ou le ciblage MCP échoue, demander à l'utilisateur d'ouvrir ou de reprendre une session depuis ce worktree et attendre sa confirmation. Appliquer ces vérifications lors de la reprise d'un worktree existant.

## Étape 2 — Découper la story et committer le découpage

1. Depuis le worktree dédié, exécuter les instructions de `ia/skills/tasks-fr/SKILL.md` sur l'identifiant normalisé. Les tâches doivent être générées et vérifiées dans `docs/stories/<id>/story/`.
2. Si des tâches existent déjà, les préserver : déterminer si le découpage avait déjà été commencé et demander à l'utilisateur s'il faut le reprendre ou le régénérer avant toute modification. Si `docs/stories/<id>/story/questions.md` est créé, suspendre immédiatement l'exécution. Présenter le contexte et demander à l'utilisateur de répondre dans ce fichier ; ne pas commencer les tâches ni committer un découpage partiel. Reprendre uniquement après sa réponse et la mise à jour des tâches par `tasks-fr`.
3. Ne continuer que lorsque `tasks-fr` a terminé sa vérification et qu'aucune question ne reste ouverte. Utiliser alors `commit-message` pour proposer le message du commit de découpage.
4. L'utilisateur ayant demandé explicitement le commit du découpage, créer ce commit après avoir proposé le message et vérifié le contenu : inspecter les différences, sélectionner uniquement les fichiers de tâches générés ou mis à jour pour cette story et leurs exemples associés, puis vérifier le diff indexé avant de committer. Ne pas inclure la story source, les changements préexistants, ni aucun fichier hors du découpage. Si le périmètre est ambigu ou contient des changements étrangers, suspendre le commit et demander à l'utilisateur.
5. Confirmer le commit et son contenu avant de commencer l'implémentation.

## Étape 3 — Exécuter les tâches séquentiellement

Pour chaque tâche `task-YYY.md` encore sans suffixe `-done`, dans l'ordre défini par les dépendances :

1. Lire et suivre son prompt intégralement ; inspecter le code concerné dans le worktree.
2. Implémenter la tâche et les tests requis. Ne pas réduire, désactiver ou supprimer des tests pour contourner un échec.
3. Exécuter les commandes exactes du critère de fin de la tâche. Pour un bug, vérifier le comportement défaillant avant la correction lorsque cela est possible, puis confirmer qu'il est corrigé.
4. En cas d'échec, ne pas renommer la tâche. Analyser l'échec et le corriger si cela reste dans le périmètre ; sinon, exposer les faits et inviter l'utilisateur à débloquer la situation. Conserver le worktree et attendre.
5. Après réussite des tests, renommer la tâche et ses fichiers associés en `-done` conformément à `tasks-fr`. Présenter le résumé et les résultats des tests, puis inviter l'utilisateur à tester le résultat et attendre son retour avant de poursuivre.
6. Si le retour utilisateur demande une correction, la traiter et refaire les validations avant de continuer. Si une nouvelle décision est requise, s'arrêter et la demander.

## Étape 4 — Clôturer la story et préparer la livraison

Quand toutes les tâches générées sont marquées `-done` et qu'aucune tâche non terminée ni question ouverte ne subsiste :

1. Renommer le dossier `docs/stories/<id>/` en `docs/stories/<id>-done/`. Garder l'identifiant numérique inchangé dans le nom de branche et dans le pied de commit `Refs: <id>`.
2. Rechercher les références explicites à l'ancien chemin de cette story, mettre à jour uniquement les références rendues obsolètes par ce renommage et vérifier les liens résultants. Ne pas modifier les modèles génériques ni d'autres stories sans nécessité.
3. Exécuter `ia/skills/commit-message/SKILL.md` sur les changements finaux de la story et présenter le message recommandé ainsi qu'un résumé des changements et tests. Ne pas créer le commit final à la place de l'utilisateur.
4. Inviter l'utilisateur à examiner la solution et à demander les ajustements souhaités. Attendre son accord avant de passer à la publication. Si des ajustements sont demandés, les effectuer, exécuter les validations nécessaires et présenter de nouveau le diff et le message.
5. Si l'utilisateur approuve, lui demander de committer les changements finaux et de pousser la branche. Ne jamais pousser sans demande explicite. Attendre la confirmation et vérifier que la branche poussée contient le commit attendu.
6. Créer la pull request vers la branche principale si l'outil d'hébergement et l'authentification nécessaires sont disponibles et que l'utilisateur a approuvé la publication. Sinon, fournir le titre, la description et les étapes nécessaires pour que l'utilisateur la crée. Ne pas supprimer le worktree à cette étape.

## Étape 5 — Après intégration de la pull request

1. Attendre que l'utilisateur confirme l'intégration, ou vérifier l'état de la pull request avec l'outil disponible. Ne pas déduire qu'elle est intégrée depuis un simple push ou une approbation.
2. Avant tout nettoyage, vérifier que le worktree dédié est propre et que le chemin correspond exactement au worktree créé pour cette story. S'il contient des changements, les conserver et demander à l'utilisateur comment les traiter.
3. Supprimer uniquement le worktree dédié, sans option forcée. Ne pas supprimer la branche locale ou distante sauf demande explicite.
4. Confirmer la fusion et le nettoyage effectué. Si la PR n'est pas fusionnée ou son état ne peut pas être vérifié, garder le worktree et inviter l'utilisateur à le supprimer après fusion.

## Reprise après une pause

À chaque pause, donner l'identifiant de story, le chemin du worktree, la branche, l'étape atteinte, les fichiers/questions concernés, les validations effectuées et l'action attendue de l'utilisateur. Lors de la reprise, vérifier ces éléments dans le worktree avant d'agir ; ne pas recommencer un commit, un renommage ou une suppression déjà effectué.
