---
title: "Gérer plusieurs clients"
date: 2026-06-15T22:54:47+01:00
draft: false
weight: 10
archetype: "default"
---
Un utilisateur peut gérer plusieurs **clients** et passer de l’un à l’autre. Cela permet par exemple de représenter la situation d’un gestionnaire qui tient les données de plusieurs clientes et clients. En outre, un accès en lecture propre peut être créé pour un **client**, afin que la cliente ou le client puisse consulter ses données pendant que le conseiller les entretient. Si vous souhaitez au contraire donner à une personne uniquement un accès en lecture à vos **propres** données, sans créer de client indépendant, utilisez [Partager l’accès en lecture à ses propres données]({{% relref "/tenantportfolio/client/sharereadaccess" %}}). Les principes communs aux deux fonctions sont décrits sous [Accès partagé – principes]({{% relref "/tenantportfolio/client/sharedaccess" %}}).

## Les deux rôles
Deux rôles se font face. Le **conseiller** est un utilisateur ordinaire qui crée et gère plusieurs **clients** et passe de l’un à l’autre. Le **client avec accès en lecture** est la cliente ou le client qui se connecte pour consulter exclusivement ses données. Un même **client** est donc géré par le conseiller et lu par la cliente ou le client.

{{< mermaid >}}
graph LR
    B[Conseiller] -->|gère| K1[Client A]
    B -->|gère| K2[Client B]
    B -->|gère| K3[Client C]
    K1 -->|Accès en lecture| C1[Cliente A]
    K2 -->|Accès en lecture| C2[Client B]
{{< /mermaid >}}

## Du point de vue du conseiller
Pour qu’un utilisateur puisse agir en tant que conseiller, une administratrice ou un administrateur doit lui attribuer au moins le rôle **Utilisateur sans limites**. Les activités du conseiller sont accessibles via le menu **Client**, dont la structure est décrite sous [Accès partagé – principes]({{% relref "/tenantportfolio/client/sharedaccess" %}}).

### Créer un client
1. Dans le menu **Client**, choisir l’entrée **Créer un client**.
2. Dans la boîte de dialogue, saisir l’**adresse e-mail** de la cliente ou du client et attribuer un **mot de passe** ; par sécurité, le mot de passe est saisi deux fois.
3. Confirmer avec le bouton **Créer un client**.

Un nouveau **client** est alors créé, auquel le conseiller a immédiatement un accès complet. La cliente ou le client reçoit automatiquement les données de connexion – identifiant et mot de passe – par e-mail. Le conseiller saisit ensuite les données du nouveau client comme pour son propre client, en y passant d’abord.

### Passer à un client
1. Dans le menu **Client**, choisir l’entrée **Passer au client**.
2. La boîte de dialogue **Mes clients** liste les clients gérés avec les colonnes **E-mail** et **Nom du client**. Le client dans lequel on se trouve n’apparaît pas dans la liste.
3. Cliquer sur le symbole de changement dans la ligne du client souhaité.

L’application se recharge et affiche les données du client choisi. Le conseiller y travaille avec tous les droits de modification, comme s’il était connecté avec son propre **client**.

### Supprimer un client
1. Dans le menu **Client**, choisir l’entrée **Passer au client** pour ouvrir la boîte de dialogue **Mes clients**.
2. Cliquer sur le symbole de suppression – la corbeille – dans la ligne du client concerné.
3. Confirmer la demande de sécurité.

Toutes les données et l’accès en lecture de la cliente ou du client sont ainsi définitivement supprimés. Le **client** dans lequel on se trouve ne peut pas être supprimé ; il faut d’abord passer à un autre client ou revenir à soi.

### Revenir à son propre client
Avec l’entrée **Retour à moi** du menu **Client**, le conseiller revient à tout moment d’un client géré à son propre **client**.

## Du point de vue du client
La cliente ou le client reçoit un e-mail avec l’identifiant, qui correspond à son adresse e-mail, ainsi qu’un mot de passe. Avec ces informations, la connexion se fait de la manière habituelle. Une vue en lecture seule de ses propres données est ensuite disponible. Les effets du mode lecture sont décrits sous [Accès partagé – principes]({{% relref "/tenantportfolio/client/sharedaccess" %}}).

{{< mermaid >}}
sequenceDiagram
    participant B as Conseiller
    participant GL as {{< app >}}
    participant K as Cliente ou client
    B->>GL: Créer un client avec e-mail et mot de passe
    GL->>K: E-mail avec les données de connexion
    GL-->>B: Accès complet au client
    K->>GL: Connexion avec e-mail et mot de passe
    GL-->>K: Vue en lecture seule des données
{{< /mermaid >}}

## Autorisations en détail
L’aperçu suivant montre quelles activités sont ouvertes aux deux rôles. Le conseiller a dans chaque **client** qu’il gère les mêmes droits que dans le sien.

| Activité | Conseiller | Client avec accès en lecture |
| --- | :---: | :---: |
| Consulter les données | ✓ | ✓ |
| Créer, modifier ou supprimer des données | ✓ | ✗ |
| Passer d’un client géré à l’autre | ✓ | ✗ |
| Créer un nouveau client | ✓ | ✗ |
| Supprimer un client géré | ✓ | ✗ |
| Modifier son propre mot de passe | ✓ | ✓ |
| Modifier sa propre langue | ✓ | ✓ |
| Menu **Client** visible | ✓ | ✗ |
