---
title: "Accès partagé – principes"
date: 2026-06-15T22:54:47+01:00
draft: false
weight: 5
archetype: "default"
---
Un utilisateur appartient à un **client** et voit ses propres données. {{< app >}} offre en plus deux fonctions apparentées qui reposent sur le même modèle d’accès et fonctionnent toutes deux via le menu **Client** et un mode lecture :
- [Gérer plusieurs clients]({{% relref "/tenantportfolio/client/managedclients" %}}) : un conseiller crée plusieurs clients **indépendants**, les gère et passe de l’un à l’autre.
- [Partager l’accès en lecture à ses propres données]({{% relref "/tenantportfolio/client/sharereadaccess" %}}) : un propriétaire donne à une autre personne un accès en lecture seule à ses **propres** données.

Cette page décrit ce qui est commun aux deux fonctions. Les particularités figurent sur les deux pages liées.

## Le menu Client
Dès que la fonction est activée pour l’installation, le menu supplémentaire **Client** apparaît dans la barre de menus, après le menu **Paramètres**. Les entrées qu’il contient dépendent du rôle et du fait que l’on se trouve dans son propre client ou dans un client tiers.

| Entrée | Visible pour |
| --- | --- |
| **Créer un client** | Conseillers (au moins **Utilisateur sans limites**) |
| **Passer au client** | Tout utilisateur non lecteur qui peut passer à un autre client |
| **Partager l’accès en lecture** | Tout utilisateur non lecteur, dans son propre client |
| **Lecteurs partagés** | Tout utilisateur non lecteur, dans son propre client |
| **Retour à moi** | Tant que l’on se trouve dans un client tiers (même en mode lecture) |

## Changer et revenir
Avec **Passer au client**, la boîte de dialogue **Mes clients** s’ouvre et liste tous les clients auxquels on peut accéder, aussi bien ceux que l’on gère que ceux qui ont été partagés avec soi. Le client dans lequel on se trouve n’apparaît pas dans la liste. Après un clic sur le symbole de changement, l’application se recharge et affiche les données du client choisi. Avec **Retour à moi**, on revient à tout moment à son propre **client**.

## Mode lecture
Le droit de lecture seule sur un **client** est vérifié à chaque requête, de sorte qu’un retrait de l’accès agit immédiatement. En mode lecture, les actions de création, de modification et de suppression ne sont même pas affichées dans les menus, et le menu **Client** reste masqué à l’exception de l’entrée **Retour à moi**. Indépendamment de l’interface, le serveur refuse en plus toute tentative de modification, de sorte que les données restent protégées dans tous les cas. Son propre compte reste en revanche entre ses mains : le menu **Paramètres** permet à tout moment de modifier le mot de passe et la langue.

{{< mermaid >}}
graph LR
    A[Conseiller] -->|gère des clients indépendants| K1[Client A]
    A -->|gère des clients indépendants| K2[Client B]
    O[Propriétaire] -->|partage ses propres| P[Données]
    P -->|Accès en lecture| R[Lectrice ou lecteur]
{{< /mermaid >}}

{{% callout note %}}
Le menu **Client** n’apparaît que si la fonction a été activée pour l’installation. Si elle n’est pas disponible, l’exploitant ne l’a pas activée.
{{% /callout %}}
