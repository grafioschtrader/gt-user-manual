---
title: "Widgets pour les administrateurs"
date: 2026-11-13T15:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Outre les widgets de tous les rôles, un utilisateur dont le rôle le plus privilégié est **Administrateur** voit la carte suivante. Le rôle **Utilisateur privilégié** ne la reçoit pas.

## Demandes de modification de limite
La carte rassemble les demandes qui nécessitent un administrateur. Il s’agit d’une part des demandes par lesquelles un utilisateur demande la modification de sa limite quotidienne, d’autre part des demandes de déblocage d’utilisateurs déconnectés pour trop d’infractions. Les deux types figurent dans un même tableau, les plus récentes en haut. Le déroulement complet est décrit dans la section [Propositions de modification]({{% relref "/admindata/user#propositions-modification" %}}) des paramètres des utilisateurs. Le paramètre enregistré **Nombre maximal de lignes** limite le tableau ; il vaut cinq lignes par défaut et accepte les valeurs de 1 à 20.

Le titre indique le nombre de demandes ouvertes ; en dessous figure le nombre d’**utilisateurs concernés**. Le tableau contient **Pseudonyme**, **Heure de création**, **Objet d’information**, **Limite quotidienne demandée**, **Valable jusqu’au** et **Remarque sur la modification de données**. En l’absence d’entrées, **Aucune entrée en attente.** s’affiche.

Pour une demande de déblocage, **Objet d’information** indique le motif de la déconnexion, par exemple **Trop de dépassements de la limite de requêtes** ou **Trop d’infractions données tierces/limite de données**. **Limite quotidienne demandée** et **Valable jusqu’au** restent alors vides ; la justification de l’utilisateur figure dans **Remarque sur la modification de données**.

La cellule **Heure de création** a un fond rouge pour que les nouvelles demandes se remarquent. Le rouge est le plus intense le jour de la création, s’atténue chaque jour et disparaît après cinq jours ; les demandes plus anciennes n’ont plus de fond coloré.

**Ouvrir la vue complète** mène à l’[administration des utilisateurs]({{% relref "/admindata/user" %}}). Une proposition de modification de limite y apparaît dans la colonne **L** du tableau des utilisateurs, une demande de déblocage dans la colonne **U**. Une demande de modification de limite est un indice et non la preuve que l’utilisateur est déjà bloqué ; le blocage pour infractions répétées est une procédure distincte de la même page. Une demande de déblocage suppose en revanche que l’utilisateur a déjà été déconnecté.
