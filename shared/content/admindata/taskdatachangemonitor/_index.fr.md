---
title: "Moniteur de traitement par lots"
date: 2026-11-30T12:00:00+01:00
draft: false
weight: 40
archetype: "default"
---
{{< app short >}} est une **application client-serveur** dont le backend est conçu pour un **fonctionnement 24 h/24, 7 j/7**. Cela permet d’exécuter différentes **tâches de fond** dans des **files d’attente**, voir [Files d’attente](#files-attente). Le **moniteur de traitement par lots** permet de surveiller si l’exécution d’une tâche de fond a réussi. Ces **tâches de fond** peuvent naître de deux **événements** :
- **Programmées** : le fichier de configuration **`application.properties`** définit certaines tâches avec une heure d’exécution comme propriété.
- **Modifications de données** : lorsque certaines données changent, cela peut avoir des effets sur d’autres données, et une ou plusieurs tâches de fond supplémentaires sont créées pour leur traitement.

Si aucune tâche de fond n’est en cours, les tâches en attente sont recherchées dans un cycle de 15 secondes.

## Files d’attente {#files-attente}
La plupart des tâches de fond s’exécutent strictement l’une après l’autre dans la file d’attente principale ; au plus une tâche y est en cours à la fois. Les tâches qui attendent surtout un service externe et durent longtemps ont une file d’attente propre, afin de ne pas retenir la file principale. Le délai d’expiration, l’interruption et le signalement d’une tâche bloquée fonctionnent de la même manière dans chaque file d’attente.

## Pourquoi ce moniteur ?
Malheureusement, presque aucun logiciel ne fonctionne sans erreur, et {{< app short >}} ne fait pas exception. Le moniteur de traitement par lots offre les avantages suivants :
- Surveillance plus simple des erreurs éventuelles d’une tâche de fond grâce à la **ligne de tableau dépliable** plutôt qu’au **fichier journal** général.
- Création manuelle de tâches de fond, par exemple pour exécuter à nouveau une **tâche de fond échouée**.
- Vérification qu’une tâche de fond a bien été créée et aperçu de sa **durée d’exécution**.

{{% callout info %}}
Il est possible que certaines **tâches de fond programmées** définies dans `application.properties` soient exécutées indépendamment de ce **moniteur de traitement par lots**, parce qu’elles ne profitent pas des avantages mentionnés ci-dessus.
{{% /callout %}}

## Propriétés et colonnes du tableau
Chaque utilisateur peut consulter le moniteur de traitement par lots. La **modification** nécessite les **droits d’administrateur**. Les différentes tâches de fond ne sont décrites ici que partiellement ; certaines exigent une bonne connaissance de l’architecture de {{< app short >}}. Certaines tâches de fond ont des effets à la fois sur les **données privées** et sur les **données partagées**.
- **Objet d’information** et ID de l’**entité** : certains paramètres doivent parfois être transmis à la tâche de fond ; c’est le rôle de ces deux propriétés.
- **Priorité** : si l’« **Heure de début au plus tôt** » de plusieurs tâches est passée, l’ordre d’exécution suit leur **priorité**.
- **Statut** : l’état du processus, comme « **En attente** », « **En cours** », « **Exécutée** », etc.

### Ligne de tableau dépliable
Si l’indicateur d’une ligne dépliable est présent, la tâche de fond n’a pas pu être exécutée sans erreur. Ces informations peuvent être très utiles au développeur du logiciel, voire à l’administrateur.

## Créer, copier et modifier des tâches de fond
La **création** d’une tâche de fond n’est presque jamais nécessaire. On copie plutôt une tâche de fond échouée pour l’exécuter à nouveau, après avoir éventuellement corrigé les données nécessaires.

## Supprimer des tâches de fond
Les administrateurs peuvent, via le menu contextuel **Supprimer toutes les tâches Zombie/nettoyée**, supprimer en une seule fois toutes les tâches au statut **Zombie/nettoyée**. Après confirmation, ces tâches sont supprimées de toutes les files d’attente, indépendamment de l’onglet ouvert et des filtres définis. Les tâches ayant d’autres statuts, en particulier **Zombie** et **En cours**, sont conservées. Le tableau est ensuite rechargé et le nombre de tâches supprimées est affiché.

Les tâches de fond qui ne sont pas en cours peuvent être supprimées manuellement. Le système supprime en outre des tâches de fond sur la base de la propriété **Heure de fin**. La durée de conservation en jours est définie par `g.task.data.days.preserve` dans les **paramètres globaux**.

## Interrompre une tâche de fond en cours
Il peut être nécessaire d’interrompre ou d’annuler une tâche de fond. L’**administrateur** peut interrompre une tâche de fond en cours si elle le permet. Le menu contextuel ne propose l’interruption que pour ces tâches, et elle porte exactement sur la tâche choisie, même si plusieurs tâches sont en cours dans une file d’attente. Il n’est pas garanti que l’interruption réussisse dans tous les cas.

{{% callout info %}}
Un délai d’expiration s’applique également. Le système tente alors de mettre fin à la tâche ; en cas d’échec, la tâche reçoit le statut **Zombie**. Ce thread continue de s’exécuter, mais ne bloque pas les autres tâches non encore exécutées. Le délai d’expiration et le statut Zombie s’appliquent par tâche, dans chaque file d’attente. Au redémarrage de l’instance {{< app short >}}, ces tâches reçoivent le statut **Zombie/nettoyée**.
{{% /callout %}}

## Filtre des types de tâches
Avec un nombre croissant de tâches de fond différentes, il peut devenir difficile de se concentrer sur certaines catégories. Le menu permet d’ouvrir une boîte de dialogue de filtre pour choisir les types de tâches à afficher. Les filtres choisis sont enregistrés dans le navigateur et conservés lors des visites suivantes. En l’absence de filtre, toutes les tâches de fond sont affichées.
