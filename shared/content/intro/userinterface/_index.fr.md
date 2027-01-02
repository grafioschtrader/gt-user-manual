---
title: "Interface utilisateur"
date: 2026-10-31T12:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
L’application s’exécute dans un navigateur web ; {{< app short >}} est donc une **application client-serveur**, composée d’un **frontend** et d’un **serveur** comme **backend**. Le **client** est une **application web monopage** qui, après la **connexion**, se compose d’un seul document HTML dont certaines parties sont actualisées ou remplacées dynamiquement. Après l’appel des premières pages, le **serveur** devient un simple fournisseur de données pour le client ; la préparation des données pour l’utilisateur est assurée par le navigateur web.

## Organisation de l’interface utilisateur
Outre la **barre de menus**, l’interface utilisateur se divise en trois parties : la **zone de navigation**, la **zone principale** et la **zone supplémentaire**. En déplaçant la **barre de séparation** entre ces zones, vous adaptez leur taille à vos besoins. Si le **contenu** actuel met en œuvre une **commande**, cette zone peut être activée ; l’activation est signalée par un **cadre bleu**. Les menus **Affichage** et **Modifier** s’adaptent alors au contenu actif. Les **éléments** du sous-menu **Modifier** figurent aussi dans le **menu contextuel**, ce qui rend les commandes fréquentes plus rapides d’accès. Les fonctions très utilisées du sous-menu **Affichage** peuvent également être disponibles dans le menu contextuel. Dans un **navigateur de bureau**, le menu contextuel s’ouvre avec le **clic droit de la souris**.

#### Barre de menus
Les éléments **Paramètres**, **Se déconnecter** et **Aide** sont statiques.
{{% callout note %}}
**Pourquoi le bouton droit de la souris ?**\
De nombreuses commandes peuvent s’appliquer à certaines entités. Les réaliser avec des boutons prendrait beaucoup de place.
{{% /callout %}}

#### Zone de navigation
La **zone de navigation** contient l’**arborescence de navigation**, qui commande le contenu de la **zone principale**. La **navigation** est hiérarchique et mélange des **éléments statiques** et des **éléments dynamiques** dérivés de vos données. Les éléments du niveau supérieur sont appelés **éléments principaux**. Le premier élément principal est le **tableau de bord**, si cette fonction est activée pour l’installation ; voir [Tableau de bord]({{% relref "/dashboard" %}}). Chaque **élément** a une fonction : le contenu de la **zone principale** change avec le choix d’un élément, qu’il s’agisse d’un élément principal ou d’un sous-élément.

#### Zone principale avec les données
La **zone principale** reflète le contenu de l’élément choisi dans l’**arborescence de navigation**. Les données y sont affichées dans des tableaux ou d’autres structures. La zone principale est souvent divisée en **onglets** ; un clic sur l’onglet correspondant met une autre page au premier plan.

#### Zone supplémentaire avec graphiques et données
La **zone supplémentaire** se trouve sous la zone principale. Son contenu dépend largement des interactions dans la **zone principale**, par exemple l’affichage d’un graphique relatif aux données de la zone principale. Cette zone n’est pas effacée ni écrasée automatiquement ; son contenu n’est donc pas forcément lié à l’affichage de la **zone principale**.

{{% callout note %}}
**Pourquoi ces trois zones ?**\
De nouvelles fonctions s’intègrent facilement dans ces trois zones. La zone de navigation peut croître en profondeur et en largeur, la zone principale peut être complétée par des onglets et la zone supplémentaire peut afficher différents contenus.
{{% /callout %}}

## Boîtes de dialogue
La saisie de données par l’utilisateur se fait exclusivement dans des **boîtes de dialogue modales**. Une boîte de dialogue modale s’ouvre au premier plan et limite l’interaction à cette boîte ; la page web en arrière-plan s’assombrit (**lightbox**). La boîte de dialogue modale permet de saisir des **entités** sans enfreindre le principe de l’**application web monopage** : la page actuelle n’est pas quittée.

La modification d’une **entité** dans une boîte de dialogue est très interactive. La saisie de l’utilisateur modifie la visibilité des **éléments de saisie** : des champs apparaissent ou disparaissent, d’autres modifient leur interactivité.

Les champs obligatoires sont marqués d’un astérisque. En cas de saisie invalide, la boîte de dialogue affiche un message au champ concerné ; tant que les saisies sont invalides, **Enregistrer** reste bloqué. Si le serveur signale une erreur de champ lors de l’enregistrement, corrigez la valeur contestée avant d’enregistrer à nouveau. Si l’enregistrement échoue, vos saisies restent dans la boîte de dialogue ouverte.

## Modifier et vérifier du YAML {#yaml-editor}
Certains paramètres sont saisis sous forme de texte YAML. L’éditeur vous aide par une coloration, des propositions de champs et de valeurs et des explications lorsque vous survolez un champ avec le pointeur de la souris. Les indentations font partie de la structure YAML et doivent être conservées lors de la modification. Pendant la saisie, l’éditeur détecte les erreurs de syntaxe et marque l’endroit concerné. **Vérifier** examine en plus si les champs et les valeurs correspondent au modèle ; la vérification n’enregistre rien. L’enregistrement vérifie les saisies à nouveau et refuse un texte invalide ; le texte saisi reste alors dans la boîte de dialogue pour être corrigé.

## Date, heure et fuseau horaire
Les jours calendaires restent tels que vous les saisissez. Pour les vérifications de jours écoulés, {{< app short >}} utilise le fuseau horaire actuel de votre navigateur ; même après un changement d’heure, aucune nouvelle connexion n’est nécessaire.

Les moments des événements du système, par exemple les messages et les fenêtres de maintenance, sont affichés dans votre heure locale. Les traitements de fond automatiques et les limites d’utilisation quotidiennes se fondent en revanche sur l’heure UTC. Votre minuit local n’est donc pas forcément le début d’un nouveau jour de traitement sur le serveur.
