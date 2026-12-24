---
title: "Éléments de commande"
date: 2026-12-10T12:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
## Éléments de commande
{{< app short >}} se compose de différents éléments de commande. Certains **éléments de commande** sont plus complets que d’autres et permettent des réglages propres à l’élément lui-même.

### Tableau
Les éléments **Tableau**, **Arborescence** et **Tableau hiérarchique** sont les éléments d’interaction de base de {{< app short >}}.

#### Stockage web et tableau
Le tableau est un **élément d’interaction** souvent utilisé pour présenter des données. Pour certaines vues, le navigateur web enregistre des réglages relatifs aux colonnes affichées dans la **mémoire locale**. Ce [stockage web](https://fr.wikipedia.org/wiki/Stockage_web_local) n’est pas effacé à la fermeture du navigateur et est de nouveau disponible pour la configuration du tableau à la session suivante.

#### Ligne de tableau dépliable
Certains tableaux affichent un **symbole de dépliage** dans la première colonne. Un clic déplie la ligne verticalement et fait apparaître des détails. Un nouveau clic sur le **symbole de dépliage** replie la ligne.

#### Info-bulle dans l’en-tête
Une info-bulle est disponible sur certaines **cellules d’en-tête**. Elle apparaît lorsque le pointeur de la souris reste un court instant sur la cellule.

### Tri des colonnes
Dans la plupart des tableaux, vous pouvez trier les données selon une ou plusieurs colonnes. Un clic sur l’**en-tête de colonne** trie le tableau selon cette colonne ; un nouveau clic inverse l’ordre. De nombreux tableaux prennent en charge le **tri sur plusieurs colonnes** : maintenez la **touche Ctrl** enfoncée et cliquez sur d’autres en-têtes. Le tri tient compte du type de données : les nombres sont triés numériquement et les textes alphabétiquement. Pour les colonnes à valeurs traduites, le tri suit les textes affichés et non les valeurs internes.

### Filtre
Les tableaux peuvent disposer d’une **ligne de filtre** sous la ligne d’en-tête. Elle permet de restreindre les données affichées selon différents critères. Selon le type de données de la colonne, différentes possibilités de filtrage sont disponibles. Pour les **colonnes de texte**, vous saisissez un terme de recherche ou choisissez parmi les valeurs existantes. Pour les **nombres**, un menu propose différents opérateurs de comparaison. Pour les **colonnes de date**, un calendrier s’ouvre ; vous pouvez en outre choisir entre une date exacte et des dates antérieures ou postérieures à une date donnée. Les options disponibles sont **Aucun filtre**, **Égal**, **Égal ou antérieur** et **Égal ou postérieur**. Les filtres se définissent par colonne et se combinent : seules les lignes qui remplissent toutes les conditions sont affichées.

### Afficher et masquer des colonnes
Dans de nombreux tableaux, vous pouvez choisir la visibilité de chaque colonne. Cette fonction se trouve dans le menu **Affichage** de la barre de menus, dès que le tableau est activé. Le sous-menu contient l’entrée **Afficher/masquer des colonnes**, qui liste toutes les colonnes disponibles. Les colonnes visibles sont marquées d’un carré plein, les colonnes masquées d’un carré vide. Un clic sur un nom de colonne inverse sa visibilité. Vos réglages sont enregistrés dans la mémoire locale du navigateur et rétablis automatiquement à la prochaine ouverture de {{< app short >}}.

### Ligne d’en-tête et colonnes fixes
Dans de nombreux tableaux, la **ligne d’en-tête** reste en place lors du défilement vertical, afin que les intitulés des colonnes restent visibles même dans les longues listes. Certains tableaux larges permettent en outre de fixer des colonnes sur le bord gauche. Le nombre se règle dans la boîte de dialogue **Afficher/masquer des colonnes** avec le curseur **Colonnes fixées à gauche**. Ce réglage est lui aussi enregistré dans la mémoire locale du navigateur.

## Présentation compacte des données
De nombreuses applications web modernes misent sur de grands espaces, de grandes tuiles et peu de chiffres par écran. {{< app short >}} privilégie au contraire l’**utilité avant l’esthétique** : qui gère des données veut voir et comparer le plus d’informations possible en même temps, sans changer constamment de page. Dans le même esprit, {{< app short >}} montre le plus de données possible à tous les rôles d’utilisateur, voir [Visibilité dans l’interface utilisateur]({{% relref "/intro/userrights#visibilite" %}}).

Une présentation compacte affiche plus de lignes et de colonnes à l’écran. Les éléments de commande décrits ci-dessus y contribuent :
- La **ligne de tableau dépliable** affiche les détails directement sous la ligne, sans quitter la vue ni perdre le tri, les filtres ou la position dans la liste.
- Le **tri sur plusieurs colonnes** et la **ligne de filtre** restreignent de grandes quantités de données de manière ciblée.
- La **ligne d’en-tête fixe** et les **colonnes fixées à gauche** conservent l’orientation lorsque le tableau dépasse l’écran.
- **Afficher/masquer des colonnes** vous laisse décider de la densité d’un tableau.
- Le **menu contextuel** propose de nombreuses commandes sans que des boutons prennent de la place.
- La **zone supplémentaire** affiche un graphique sous les données, de sorte que tableau et diagramme sont visibles en même temps.
- La saisie dans des **boîtes de dialogue modales** laisse la vue actuelle en arrière-plan ; après l’enregistrement, vous êtes exactement là où vous étiez.

## Propriétés
Certaines classes d’information ont la propriété générale **Remarque**, qui sert à consigner une note. Elle n’est plus mentionnée dans la suite de cette documentation.

### Fonctions de base des diagrammes
Les diagrammes sont affichés dans la **zone supplémentaire** sous la zone principale. Ils s’ouvrent le plus souvent par le **menu contextuel** ou le menu **Affichage**. La **légende** montre les séries de données et permet de masquer ou d’afficher une série d’un clic. Lorsque vous survolez le diagramme avec la souris, des informations détaillées sur les points de données s’affichent. Le contenu de la zone supplémentaire est conservé lorsque vous passez à d’autres vues.
