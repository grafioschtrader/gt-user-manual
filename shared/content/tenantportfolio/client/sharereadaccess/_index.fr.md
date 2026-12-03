---
title: "Partager l’accès en lecture à ses propres données"
date: 2026-06-15T22:54:47+01:00
draft: false
weight: 20
archetype: "default"
---
Cette fonction vous permet de donner à une autre personne un accès en lecture à vos **propres** données. Vous conservez votre **client** et continuez à l’entretenir vous-même ; l’autre personne peut uniquement lire. C’est ce qui distingue cette fonction de [Gérer plusieurs clients]({{% relref "/tenantportfolio/client/managedclients" %}}), où un conseiller crée un client **indépendant** pour la cliente ou le client. Les principes communs – le menu **Client**, le changement de client et le mode lecture – sont décrits sous [Accès partagé – principes]({{% relref "/tenantportfolio/client/sharedaccess" %}}).

## Qui peut partager
Chaque utilisateur inscrit peut partager l’accès en lecture à ses propres données, tant qu’il se trouve dans son propre **client** et n’a pas lui-même un accès en lecture seule. Il utilise pour cela l’entrée **Partager l’accès en lecture** du menu **Client**.

## Deux possibilités
Selon que la destinataire ou le destinataire possède déjà un compte dans cette installation {{< app >}}, deux possibilités se présentent :
- **Déjà inscrit** : la personne reçoit un accès en lecture à vos données. Elle passe ensuite dans votre **client** via **Passer au client** et voit vos données en mode lecture.
- **Pas encore inscrit** : un accès en lecture seule est créé, et le mot de passe attribué est envoyé automatiquement à la personne par e-mail. Après la connexion, elle voit directement vos données en mode lecture, sans posséder de données propres.

## Accorder l’accès en lecture
1. Dans le menu **Client**, choisir l’entrée **Partager l’accès en lecture**.
2. Saisir l’**adresse e-mail** de la personne souhaitée et cliquer sur **Vérifier l’e-mail**.
3. Si la personne est déjà inscrite, aucun mot de passe n’est demandé. Si elle n’est pas encore inscrite, les champs du **mot de passe** apparaissent ; par sécurité, il est saisi deux fois.
4. Terminer avec le bouton **Accorder l’accès en lecture**.

Votre propre adresse e-mail ainsi que les personnes qui ont déjà un accès en lecture sont refusées ; un avertissement apparaît alors et la saisie recommence.

## Gérer les lecteurs partagés
L’entrée **Lecteurs partagés** du menu **Client** ouvre la boîte de dialogue **Qui peut lire mon portefeuille**. Elle liste toutes les personnes avec leur **E-mail** et le type d’accès :
- **Utilisateur enregistré** : une personne avec son propre compte, à qui l’accès en lecture a été accordé.
- **Lecteurs invités en lecture seule** : un accès en lecture créé spécialement, sans données propres.

**Révoquer l’accès en lecture** retire l’accès. Pour un **utilisateur enregistré**, seul l’accès en lecture est retiré ; le compte de la personne est conservé. Un accès en lecture seule créé spécialement est entièrement supprimé.

{{< mermaid >}}
sequenceDiagram
    participant O as Propriétaire
    participant GL as {{< app >}}
    participant L as Lectrice ou lecteur
    O->>GL: Partager l’accès en lecture avec l’e-mail
    GL-->>O: Vérifier l’e-mail – pas encore inscrit
    O->>GL: Attribuer un mot de passe et accorder l’accès en lecture
    GL->>L: E-mail avec les données de connexion
    L->>GL: Connexion avec e-mail et mot de passe
    GL-->>L: Vue en lecture seule des données partagées
{{< /mermaid >}}

{{% callout note %}}
L’entrée **Partager l’accès en lecture** n’apparaît que si la fonction a été activée pour l’installation. Si elle n’est pas disponible, l’exploitant ne l’a pas activée.
{{% /callout %}}
