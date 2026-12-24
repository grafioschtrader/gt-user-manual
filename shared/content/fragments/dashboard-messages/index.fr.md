---
title: "dashboard-messages"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Messages non lus
La carte affiche les messages non lus de votre boîte de réception. L’ouverture du tableau de bord ne marque aucun message comme lu. Le paramètre enregistré **Nombre maximal de lignes** limite le tableau ; il vaut cinq lignes par défaut et accepte les valeurs de 1 à 20. Le titre indique le nombre total de messages non lus, même si le tableau est plus court.

Le tableau contient **Pseudonyme**, **Objet** et **Heure de création**. En l’absence d’entrées, **Aucune entrée en attente.** s’affiche. **Ouvrir la vue complète** mène au [système de messages]({{% relref "/admindata" %}}), où vous lisez, répondez et définissez le statut de lecture.

## Demandes de modification de données ouvertes
La carte affiche les [demandes de modification de données]({{% relref "/basedata" %}}) ouvertes. Elle a deux listes, **Pour vous** et **Soumises par vous**. Une demande peut figurer dans les deux listes, par exemple si vous êtes vous-même propriétaire de l’entité concernée et avez formulé la demande. Le **Nombre maximal de lignes** s’applique séparément à chaque liste, lui aussi de 1 à 20, cinq par défaut.

Les tableaux contiennent **Objet d’information**, **Remarque sur la modification de données** et **Heure de création**. **Ouvrir la vue complète** mène à l’onglet **Demande de modification de données pour vous** ou **Vos demandes de modification de données**.

Les demandes affichées sous **Pour vous** suivent les mêmes droits que la vue complète. Les utilisateurs des rôles **Utilisateur avec limites** et **Utilisateur sans limites** voient les demandes ouvertes portant sur des entités dont ils sont propriétaires. Les utilisateurs des rôles **Utilisateur privilégié** et **Administrateur** voient toutes les demandes ouvertes de l’instance, car ils peuvent modifier les données partagées indépendamment de leur propriétaire.
