---
title: "Données et droits des utilisateurs"
date: 2026-12-02T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
## Données
{{< app short >}} distingue les **données privées** et les **données partagées**. Pour les **données partagées**, les **droits de l’utilisateur** règlent la visibilité et la possibilité de modification. Les données d’un client sont des **données privées** inaccessibles aux autres utilisateurs. Les données partagées sont visibles par tous les utilisateurs, mais l’**autorisation** de l’utilisateur détermine s’il peut les **modifier**.

### Données privées
Les données d’un client sont **privées** : un autre utilisateur ne peut ni les voir ni les modifier.

### Données partagées
Pour les **données partagées**, ce sont les **droits d’accès** de l’utilisateur, ou le fait qu’il soit le propriétaire de l’**entité**, qui déterminent si une entité peut être **modifiée**.

#### Propriétaire d’une entité
L’**utilisateur** qui saisit une **entité** d’une **classe d’information** des données partagées en devient automatiquement le **propriétaire**. Il peut modifier cette **entité** indépendamment de ses **droits d’utilisateur**. Les utilisateurs des groupes **Utilisateur privilégié** et **Administrateur** peuvent eux aussi modifier cette **entité** sans restriction ; tous les autres utilisateurs peuvent proposer une modification au moyen d’une [demande de modification de données]({{% relref "/basedata" %}}).

#### Verrouillage optimiste
{{< app short >}} utilise un **verrouillage optimiste** fondé sur un numéro de version. Chaque entité possède un **numéro de version**, comparé lors de l’enregistrement avec celui de la base de données. S’ils ne concordent pas, un autre utilisateur a modifié l’entité avant vous, et la mise à jour échoue parce que vous avez modifié une version périmée. Rechargez alors l’entité et répétez l’opération sur la nouvelle version. Le verrouillage optimiste vous empêche d’**écraser** par mégarde les **modifications** d’autres **utilisateurs**, et les empêche d’écraser les vôtres.

## Droits des utilisateurs
Une fois son **inscription terminée**, un utilisateur est automatiquement attribué au rôle **Utilisateur avec limites**. L’exception est l’**administrateur principal**. {{< app short >}} définit les quatre **rôles d’utilisateur** suivants :

### Utilisateur avec limites {#utilisateur-avec-limites}
Un utilisateur avec limites ne peut créer ou modifier qu’un **nombre déterminé** d’**entités** d’une **classe d’information** ou de **ses entités partagées** par jour. Cela l’empêche de causer intentionnellement des dommages importants aux **données partagées**. Cette limite inclut aussi la **demande de modification de données** ; voir [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}). Si un tel utilisateur atteint une limite quotidienne, il peut demander une augmentation dans une boîte de dialogue affichée automatiquement ; le déroulement complet est décrit dans la section [Propositions de modification]({{% relref "/admindata/user#propositions-modification" %}}) des paramètres des utilisateurs.

### Utilisateur sans limites
Cet utilisateur n’est soumis à aucune restriction pour la création ou la modification de **ses données partagées**.

{{% callout note %}}
Les limites quotidiennes ne sont prédéfinies que pour le rôle **Utilisateur avec limites**, mais elles ne sont pas réservées à ce rôle : l’administrateur peut saisir une limite quotidienne pour chaque rôle et même pour un utilisateur individuel. Pour les **données partagées**, un nombre total par créateur s’applique en plus de la limite quotidienne. Les deux sont décrits sous [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}).
{{% /callout %}}

### Utilisateur privilégié
Il a les mêmes droits que l’utilisateur sans limites et peut en outre modifier les **données partagées** de tous les utilisateurs. La modification des **paramètres globaux** ne lui est pas permise.

### Administrateur
Il peut modifier toutes les **données partagées**. Il peut en outre modifier les paramètres globaux et certains paramètres des utilisateurs.

#### Administrateur principal {#hauptadmin}
L’**administrateur principal** est défini par l’adresse e-mail indiquée dans `application.properties` sous la propriété `g.main.user.admin.mail`. Il reçoit directement par e-mail les alarmes de {{< app short >}}.

{{% callout style="info" title="ID de l’utilisateur au lieu du pseudonyme" %}}
Lors de l’inscription à {{< app short >}}, un pseudonyme est demandé. Par défaut, il n’est visible que pour l’administrateur ; lorsqu’un utilisateur est référencé, son ID est alors affiché au lieu de son pseudonyme. L’administrateur peut rendre le pseudonyme visible pour tous les utilisateurs de l’instance dans les [paramètres globaux]({{% relref "/admindata/globalsettings" %}}). Cet ID est utilisé par exemple pour les demandes de modification de données et les messages.
{{% /callout %}}

## Visibilité dans l’interface utilisateur {#visibilite}
Dans de nombreuses applications web, un utilisateur ordinaire ne voit qu’une petite partie du logiciel ; les réglages, la surveillance et l’administration se trouvent dans une application distincte réservée à l’exploitant. {{< app short >}} suit délibérément une autre voie : par souci de **transparence**, le plus de données possible sont montrées à tous les rôles. Le **rôle d’utilisateur** détermine donc avant tout ce qu’un utilisateur peut **modifier**, et seulement dans quelques cas ce qu’il peut **voir**.

Pour un nouvel utilisateur, l’abondance de fonctions peut d’abord sembler un peu déroutante. Une grande partie de ce qui se trouve sous l’élément principal **Données administratives - Messages** concerne l’exploitation de l’instance. Cette ouverture a toutefois un avantage : comme chaque utilisateur a une vue proche de celle de l’administrateur, il peut détecter lui-même des problèmes, par exemple une tâche de fond échouée, et les signaler à l’administrateur par un message.

### Visible par tous, modifiable par l’administrateur
Les [paramètres globaux]({{% relref "/admindata/globalsettings" %}}) et le [moniteur de traitement par lots]({{% relref "/admindata/taskdatachangemonitor" %}}) sont ouverts à tous les rôles. Seul l’administrateur peut modifier les paramètres globaux, et seul lui peut saisir, copier ou interrompre des tâches de fond dans le moniteur. Aux autres rôles manquent simplement les éléments de menu correspondants.

### Visible uniquement par l’administrateur
Quelques données restent réservées à l’administrateur, parce qu’elles sont confidentielles ou concernent les utilisateurs de l’instance :
- Dans l’arborescence principale, seul l’administrateur voit les éléments [Clé API du connecteur]({{% relref "/admindata/connectorapikey" %}}), [Paramètres des utilisateurs]({{% relref "/admindata/user" %}}) et [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}).
- La carte [Demandes de modification de limite]({{% relref "/dashboard/adminwidgets" %}}) du tableau de bord n’est attribuée qu’à l’administrateur.
- Sans autorisation, le pseudonyme des autres utilisateurs n’est visible que pour l’administrateur, comme décrit ci-dessus sous « ID de l’utilisateur au lieu du pseudonyme ».
- Seul l’administrateur peut envoyer un message à un utilisateur individuel et consulter pour cela la liste de tous les utilisateurs. Lui seul peut aussi choisir comme destinataires les rôles « Utilisateur sans limites », « Utilisateur avec limites » et « Tous les utilisateurs », tandis que chaque utilisateur peut écrire à l’administrateur ou aux utilisateurs privilégiés.

### Demandes de modification de données
L’administrateur et l’**utilisateur privilégié** voient toutes les [demandes de modification de données]({{% relref "/basedata#demande-modification" %}}) ouvertes, car ils peuvent les accepter ou les refuser. Les autres rôles ne voient que les demandes portant sur des entités dont ils sont propriétaires. Il en va de même pour la carte **Demandes de modification de données ouvertes** du tableau de bord, qui affiche en plus pour chaque rôle ses propres demandes. Entre l’**utilisateur avec limites** et l’**utilisateur sans limites**, il n’y a aucune différence de visibilité ; ils ne se distinguent que par les limites de modification.

## Protection des données de tiers et limite de requêtes {#protection-donnees}
Le **client** de {{< app short >}} communique avec le **backend** au moyen d’une **API REST**. Cette API est une interface générale qui pourrait aussi être utilisée par un autre service. Les **données privées** doivent toutefois rester particulièrement protégées. Les accès ciblés aux données privées d’autres utilisateurs sont détectés et sanctionnés. En cas d’infractions répétées, l’utilisateur est bloqué ; le paramètre global **g.max.security.breach.count** fixe ce seuil.

### Limite de requêtes
{{< app short >}} applique une **limite de requêtes** au moyen d’un **seau à jetons** par minute et par heure. Chaque utilisateur ne peut donc adresser avec succès qu’un nombre limité de requêtes au **backend** pendant ces périodes. Cette limitation évite une pénurie de ressources et améliore la disponibilité. Dans l’usage quotidien, elle n’est guère dépassée ; sinon, l’utilisateur reçoit un avertissement. En cas d’infractions répétées et de dépassement du paramètre global **g.max.limit.request.exceeded.count**, l’utilisateur est bloqué par {{< app short >}}.
