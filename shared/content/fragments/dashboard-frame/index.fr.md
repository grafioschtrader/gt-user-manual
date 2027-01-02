---
title: "dashboard-frame"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Structure de la vue
Au-dessus des cartes figurent le titre **Tableau de bord**, le **Client actif** sous forme de numéro interne du client ainsi que les boutons **Modifier le tableau de bord** et **Tout actualiser**. Le moment **Chargé le** s’applique à toute la vue. Chaque carte porte ce même moment pour ses propres données, ainsi que le titre du widget, le nombre de lignes enregistré et son propre bouton **Actualiser**.

L’indication **Contexte de simulation** apparaît lorsque vous ne travaillez pas dans votre propre client, par exemple après être passé à un [client géré]({{% relref "/tenantportfolio/client/managedclients" %}}). Les messages non lus et les demandes de modification de données restent liés à l’utilisateur connecté, afin qu’un changement de client n’amène pas la boîte de réception d’une autre personne sur le tableau de bord.

{{% callout note %}}
L’ouverture du tableau de bord ne marque aucun message comme lu. Un message n’est lu que dans la vue complète du [système de messages]({{% relref "/admindata" %}}).
{{% /callout %}}

Un tableau de bord vide vous invite à choisir **Modifier le tableau de bord** et à ajouter l’un des widgets disponibles. Un widget qui n’est plus disponible avec les droits d’accès actuels reste invisible ; la carte peut néanmoins figurer dans la disposition enregistrée.

## Modifier la disposition
**Modifier le tableau de bord** passe en mode brouillon ; la même commande se trouve dans le menu **Modifier** dès que le tableau de bord est la zone active. En mode brouillon, les cartes n’affichent pas de chiffres actuels, mais l’indication d’enregistrer la disposition pour charger les données. À droite apparaît le **Catalogue de widgets** avec les **Widgets disponibles**. Chaque widget ne peut figurer qu’une fois sur le tableau de bord ; si toutes les cartes disponibles y figurent déjà, le catalogue l’indique.

Vous ajoutez une carte en la faisant glisser du catalogue sur la grille ou en choisissant **Ajouter un widget**. Retirez une carte avec **Retirer** ou faites-la glisser dans le catalogue ; celui-ci mémorise la largeur et les paramètres jusqu’à la fin de la modification. L’ordre se change avec la poignée, avec **Déplacer vers l’avant** ou **Déplacer vers l’arrière**. La **Largeur** d’une carte est **Un tiers**, **Moitié**, **Deux tiers** ou **Pleine largeur**. **Configurer** ouvre la boîte de dialogue avec le texte d’aide du widget et les paramètres enregistrés, par exemple le nombre maximal de lignes.

**Enregistrer le tableau de bord** reprend le brouillon. **Annuler la modification** l’abandonne. **Rétablir les valeurs par défaut** ramène le brouillon à la disposition par défaut des widgets actuellement disponibles ; seul l’enregistrement qui suit la rend effective, **Annuler la modification** conserve la disposition précédente. Si vous quittez la vue avec des modifications non enregistrées, {{< app short >}} demande si elles doivent être abandonnées.

{{< mermaid >}}
graph TD
    A[Consulter le tableau de bord] --> B[Modifier le tableau de bord]
    B --> C[Ajouter, retirer, disposer ou configurer des widgets]
    C --> D{Reprendre le brouillon ?}
    D -->|Enregistrer le tableau de bord| E[La disposition est chargée]
    D -->|Annuler la modification| A
    C --> F[Rétablir les valeurs par défaut]
    F --> D
    E --> A
{{< /mermaid >}}

Un tableau de bord peut contenir au plus 24 widgets, chacun une seule fois. Un widget que vous ne voyez plus en raison de droits modifiés reste dans la disposition enregistrée et compte toujours dans la capacité. Si la capacité est épuisée, retirez d’abord des cartes ou rétablissez la disposition par défaut.

Si une autre session enregistre d’abord, l’indication de recharger la disposition enregistrée apparaît ; votre propre brouillon reste consultable sous **Brouillon précédent non enregistré**. Une disposition d’une version non prise en charge ne peut pas être modifiée, afin de préserver la version enregistrée.

## Actualiser
**Tout actualiser** recharge chaque carte. **Actualiser** sur une carte individuelle ne recharge que celle-ci. Si l’actualisation échoue, les données chargées précédemment restent visibles et la carte indique que l’actualisation a échoué.

Les réglages que vous modifiez directement sur la carte ne font pas partie de la disposition enregistrée. Une actualisation ordinaire rétablit pour cela les valeurs enregistrées.
