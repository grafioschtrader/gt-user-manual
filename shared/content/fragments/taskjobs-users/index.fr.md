---
title: "taskjobs-users"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Utilisateurs et messages {#USERS}
### 15 - Nettoyer les inscriptions d’utilisateurs inachevées {#JOB15}
Lors de l’inscription d’un utilisateur, un jeton de vérification est créé. Le futur utilisateur doit le confirmer par e-mail dans une étape suivante. Si cette vérification n’aboutit pas, l’utilisateur et le jeton de vérification sont supprimés.

### 16 - Supprimer les jetons d’accès expirés {#JOB16}
Cette tâche fait le ménage dans les [jetons d’accès personnels]({{% relref "/intro/settings/aiassistant" %}}). Elle supprime les jetons d’accès personnels 30 jours après leur expiration. D’ici là, l’utilisateur voit encore un jeton expiré dans la boîte de dialogue et peut comprendre pourquoi un programme ne fonctionne plus. Elle supprime en outre les autorisations révoquées ou terminées d’applications connectées par OAuth, avec leurs accès. Le système crée cette tâche une fois par jour, par défaut à 23 h 40 (UTC).

### 29 - Supprimer les messages de rôle supprimés par tous les destinataires {#JOB29}
Un message adressé à un rôle d’utilisateur n’est pas supprimé lorsqu’un seul membre le supprime ; il est seulement masqué pour ce membre et reste visible pour les autres membres du rôle. Cette tâche supprime définitivement un tel sujet de message de rôle dès que chaque membre du rôle concerné l’a supprimé. Les messages échangés directement entre deux utilisateurs sont supprimés immédiatement et ne sont donc pas concernés par cette tâche. La tâche s’exécute une fois par jour, par défaut en fin de soirée (UTC).
