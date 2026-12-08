---
title: "messagesystem"
date: 2026-12-07T12:00:00+01:00
headless: true
---
## Système de messages
La demande de modification de données permet déjà de proposer de manière ciblée une amélioration de la qualité des données pour une entité individuelle. Il peut toutefois y avoir des problèmes qui ne concernent pas une entité individuelle. L’**utilisateur** doit donc pouvoir communiquer avec l’un des **rôles d’utilisateur privilégiés**. Le **système** peut en outre effectuer certaines **vérifications des données** et signaler à l’utilisateur d’éventuelles entrées manquantes. Enfin, l’**administrateur** doit pouvoir envoyer un **message à tous**, par exemple pour annoncer une interruption pour maintenance. Ce sont les principales raisons pour lesquelles {{< app short >}} met en œuvre un système de messages.

#### Message utilisateur <--> utilisateur
Seul un utilisateur du rôle Administrateur peut envoyer directement un **message initial** à un autre utilisateur. Indirectement, cela fonctionne aussi pour tous les autres utilisateurs, en créant un message à partir d’un **contexte** déterminé. Dans ce cas, le destinataire n’est pas choisi directement, mais déterminé à partir du contexte.

Pour prévenir un abus du système de messages — par exemple l’envoi direct de messages via l’interface de programmation en contournant l’interface utilisateur — le système vérifie pour un tel message contextuel que le destinataire est bien le **créateur** de l’entité référencée. Les messages qui ne remplissent pas cette condition sont refusés. Au sein d’un sujet de message existant, seuls les utilisateurs qui y participent peuvent répondre. Les utilisateurs du rôle **Administrateur** ne sont pas soumis à cette restriction de contexte.

Comme protection supplémentaire contre les abus, le nombre de messages qu’un utilisateur du rôle **avec limites** peut envoyer par jour est limité. L’administrateur le règle dans la vue [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}) avec la limite **Message(s)** du type **Modifications par jour** (valeur par défaut 200). Pour les utilisateurs aux rôles privilégiés (Administrateur ou sans limites), aucune limite de ce type n’est saisie d’emblée ; ils sont donc illimités, et l’administrateur peut en créer une à tout moment.

#### Message utilisateur <--> rôle d’utilisateur privilégié
Une communication indirecte entre deux utilisateurs a déjà lieu par le dépôt d’une demande de modification de données. L’utilisateur peut cependant vouloir adresser une demande à un rôle d’utilisateur déterminé indépendamment d’une modification d’entité.

#### Message système --> utilisateur
{{< app short >}} effectue régulièrement certaines **fonctions de surveillance** des données privées et partagées. Dans la plupart des cas, l’exhaustivité des données est vérifiée ; en cas de lacune, une interaction de l’utilisateur peut y remédier. Le système crée alors un message et le transmet à l’utilisateur concerné ou au rôle d’utilisateur compétent.

### Message(s)
Les messages sont présentés dans un **tableau hiérarchique** dont l’élément principal représente le **message initial** d’un **sujet de message** et dont les **sous-éléments** contiennent les échanges suivants.
- Pour une identification plus simple, un **sujet de message** avec **sous-éléments** est mis en évidence par une couleur sur le **message initial**.

#### Propriétés et colonnes du tableau
La plupart des propriétés sont explicites et ne sont donc pas détaillées ; certaines disposent d’une info-bulle.
- **Nombre de réponses** : un **message initial** est généralement envoyé à un rôle d’utilisateur. On peut y répondre en privé, de manière invisible pour les autres utilisateurs de ce rôle. C’est pourquoi le nombre de réponses est affiché, afin d’éviter d’éventuelles **réponses inutiles**.

#### Sujet de message d’un utilisateur
La création d’un sujet de message par un utilisateur est décrite ci-dessus. Les messages d’un tel sujet sont privés : il s’agit d’une communication entre deux utilisateurs.

#### Sujet de message d’un rôle d’utilisateur
Dans la vue **Message(s)**, les **messages initiaux** ne peuvent être envoyés qu’à un **rôle d’utilisateur**. Tous les messages d’un tel **sujet de message** sont visibles par tous les utilisateurs du rôle concerné. On peut toutefois y répondre en privé, de manière invisible pour les autres utilisateurs du rôle ; c’est la raison principale de la colonne « **Nombre de réponses** ». Un tel sujet de message de rôle n’est définitivement supprimé que lorsque chaque membre du rôle l’a supprimé ; ce nettoyage est assuré par une [tâche de fond]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB29" %}}) quotidienne.

#### Sujet de message issu d’un message système à l’utilisateur
Il convient de réagir aux messages du système et d’effectuer l’action éventuelle. Il est possible de **répondre** au message système en l’adressant à un rôle d’utilisateur déterminé, par exemple lorsque le destinataire n’est pas en mesure de résoudre lui-même le problème décrit.

### Paramètres des messages {#messagesettings}
C’est ici que se fait l’attribution entre **type de message** et **canal de communication**. {{< app short >}} prend en charge deux canaux de communication : le **message interne** dans {{< app short >}} et l’**e-mail**. Si l’utilisateur ne définit pas de paramètres individuels, les paramètres par défaut s’appliquent. Seul le rôle « Administrateur » peut transférer le message à un autre utilisateur.
- Un message envoyé à plusieurs utilisateurs est remis par défaut comme message interne ; l’utilisateur peut en plus choisir de recevoir aussi un **e-mail**. Pour l’annonce de l’administrateur à tous, l’utilisateur peut choisir **uniquement l’e-mail** — l’annonce n’est alors pas affichée comme message interne (voir l’avertissement ci-dessous).

{{% callout warning %}}
Si un utilisateur règle le canal de l’**Annonce à tous par l’administrateur** sur **uniquement l’e-mail**, l’annonce n’apparaît plus comme message interne dans sa boîte de réception. Comme {{< app short >}} ne reçoit pas d’e-mails entrants, un tel utilisateur ne peut **pas répondre** à cette annonce. Ne choisissez « uniquement l’e-mail » que si aucune réponse n’est attendue.
{{% /callout %}}

Avec la colonne **Push**, un message apparaît en plus comme notification sur les téléphones et tablettes que vous avez enregistrés pour les notifications push. La colonne n’est modifiable que pour les types de message qui peuvent être envoyés en push : les annonces et messages personnels de l’administrateur ainsi que les messages système aux utilisateurs et à l’administrateur. Le push y est d’abord désactivé. Les messages entre utilisateurs et les propositions de modification de données partagées ne sont jamais envoyés en push. Un appareil qui n’affiche pas le texte complet indique seulement « Nouveau message », car les messages peuvent avoir un contenu privé. Si un message est transféré à un autre administrateur, c’est celui-ci qui reçoit la notification push sur ses appareils et non le destinataire initial. Une notification push d’un message n’est tentée qu’une fois ; le message lui-même n’en dépend pas.

Les demandes adressées à l’administrateur — en pratique la demande **Blocage utilisateur données tierces/limite de requêtes** d’un utilisateur bloqué — parviennent à l’[administrateur principal]({{% relref "/intro/userrights#hauptadmin" %}}), c’est-à-dire à la personne dont l’adresse e-mail est définie dans `application.properties` sous `g.main.user.admin.mail`, et non à chaque administrateur. Si plusieurs personnes partagent le rôle **Administrateur**, l’administrateur principal peut transmettre une telle demande à un autre administrateur, pour répartir le travail ou pour couvrir sa propre absence, par exemple pendant les vacances. L’autre administrateur est choisi dans un menu déroulant qui liste les autres administrateurs avec leur pseudonyme ; si le choix reste vide, la demande reste chez l’administrateur principal.

{{% callout info %}}
Pour éviter une transmission sans fin, {{< app short >}} n’autorise aucune transmission qui formerait un cycle — par exemple l’administrateur A transmet à l’administrateur B alors que B transmet déjà à A, ou un administrateur transmet à lui-même. Un tel réglage est refusé.
{{% /callout %}}

| De              | À                | Type de message                                                                                                                                                       | Canal par défaut          |
|-----------------|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Utilisateur     | Utilisateur      | **Communication générale d’utilisateur à utilisateur** : un message direct entre deux utilisateurs. Seul un administrateur peut commencer directement un tel message ; les autres utilisateurs atteignent un destinataire à partir d’un contexte. | Message interne           |
| Système         | Utilisateur      | **Modification proposée pour des données partagées** : le propriétaire de données partagées est informé qu’une modification de ces données a été proposée.             | Message interne           |
| Utilisateur/Système | Administrateur | **Blocage utilisateur données tierces/limite de requêtes** : l’utilisateur bloqué souhaite revenir dans {{< app short >}}. C’est aussi visible dans les paramètres des utilisateurs. | -                         |
| Administrateur  | Chaque utilisateur | **Annonce à tous par l’administrateur** : seul l’administrateur peut envoyer un message à tous.                                                                     | Message interne et e-mail |
| Administrateur  | Utilisateur      | **Message personnel de l’administrateur** : l’administrateur peut ainsi s’entretenir directement avec un utilisateur.                                                 | Message interne et e-mail |
