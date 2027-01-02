---
title: "Jetons d’accès personnels"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
Un jeton d’accès personnel permet à un programme d’accéder à votre propre client en lecture, sans votre mot de passe. Vous ouvrez la boîte de dialogue dans la **barre de menus** via l’élément **Paramètres** avec l’entrée **Jetons d’accès personnels…**. Si vous êtes passé à un client géré, l’entrée est absente ; revenez d’abord à votre propre client avec **Retour à moi**.
{{% callout warning %}}
Les réponses que le programme reçoit avec un jeton quittent {{< app >}}. Une révocation empêche les accès futurs, mais ne supprime pas les données déjà transmises.
{{% /callout %}}
## Ce qu’un jeton permet
Avec l’autorisation **Lecture**, l’accès est exclusivement en lecture. Avec l’autorisation **Écriture**, un programme peut en outre utiliser les outils d’écriture de l’application. L’autorisation **Écriture et accès externes** couvre les deux et, en plus, des outils pour lesquels l’instance appelle des adresses indiquées par le programme ou qui créent des données visibles par d’autres utilisateurs. Il accède toujours à votre propre client avec toutes ses données, jamais à un client que vous gérez pour quelqu’un d’autre.

## Créer et révoquer des jetons
Au-dessus du tableau figure le bouton **Créer un jeton** ; la même commande se trouve dans le menu contextuel du tableau. Saisissez un **Nom du jeton** sous lequel vous le reconnaîtrez plus tard, par exemple le nom du programme ou de l’appareil, et choisissez la durée **Valable pendant (jours)** entre 1 et 365 jours. Sous **Autorisation**, choisissez **Lecture**, **Écriture** ou **Écriture et accès externes**. Un jeton avec l’une des deux autorisations d’écriture est valable 90 jours au plus ; si vous en choisissez une, la boîte de dialogue ramène une validité plus longue à 90 jours. Si votre propre client est en lecture seule, aucun jeton de ce type ne peut être créé. Après l’enregistrement, {{< app short >}} affiche le jeton une seule fois. Copiez-le immédiatement avec **Copier** ; il est alors placé dans le presse-papiers et la boîte de dialogue se ferme. Il ne peut plus être récupéré ultérieurement, car {{< app short >}} n’enregistre qu’une valeur de contrôle calculée à partir de lui.
Le tableau indique pour chaque jeton le **Début du jeton**, l’**Autorisation**, la date **Créé le**, la date d’expiration **Expire le** et la **Dernière utilisation**. Vous reconnaissez ainsi un jeton dont vous n’avez plus besoin. Sélectionnez-le dans le tableau ; à côté de **Créer un jeton** apparaît alors le bouton **Révoquer**, qui figure aussi dans le menu contextuel. Un jeton ne peut pas être modifié ; pour une autre validité, révoquez-le et créez-en un nouveau. Vous pouvez posséder au plus cinq jetons. Les jetons expirés comptent jusqu’à ce que {{< app short >}} les supprime lui-même 30 jours après leur expiration.
{{% callout warning %}}
Traitez un jeton comme un mot de passe. Ne le placez jamais dans un programme partagé avec une organisation ou une équipe : chaque membre pourrait lire vos données.
{{% /callout %}}
## Restrictions
- Un jeton n’est accepté que via une connexion chiffrée (HTTPS).
- Les jetons d’accès ne sont pas inclus dans l’[exportation des données personnelles]({{% relref "/intro/settings" %}}). Ils sont supprimés avec votre compte d’utilisateur.
- Si l’administrateur désactive les jetons d’accès, chaque jeton est refusé immédiatement et aucun nouveau jeton ne peut être créé. Vous pouvez toujours consulter et révoquer les jetons existants.
