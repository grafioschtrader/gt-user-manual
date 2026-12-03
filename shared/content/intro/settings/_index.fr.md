---
title: "Paramètres"
date: 2026-11-25T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
Les paramètres sont disponibles sous l’élément de menu **Paramètres** de la **barre de menus**.

## Modifier le mot de passe
Cette boîte de dialogue vous permet de modifier votre mot de passe actuel. Saisissez d’abord votre mot de passe actuel sous **Mot de passe actuel**, puis le **Nouveau mot de passe** une seconde fois sous **Confirmer le nouveau mot de passe**. Si les deux saisies ne concordent pas, la boîte de dialogue ne peut pas être enregistrée. L’administrateur de l’instance fixe les exigences auxquelles un mot de passe doit satisfaire ; le message sous le champ de saisie indique la règle en vigueur. Par défaut, un mot de passe comporte au moins huit caractères, dont au moins une lettre et un chiffre. Si le mot de passe actuel est erroné, la modification est refusée.
Après une modification réussie, vous restez connecté dans la session en cours, même si vous avez changé de client. Toutes les autres sessions de navigateur prennent fin lors de leur prochaine requête. Vous recevez un avis de sécurité par e-mail ; un code de réinitialisation en attente devient invalide. Les jetons d’accès personnels restent valables et peuvent être révoqués si nécessaire dans la boîte de dialogue **Jetons d’accès personnels**. Un compte de démonstration ne peut pas modifier son mot de passe. Si vous avez oublié votre mot de passe actuel, utilisez **Mot de passe oublié** sur la page de connexion.
{{% callout note %}}
Si l’administrateur durcit la règle de mot de passe, votre mot de passe actuel peut ne plus la respecter. Dans ce cas, la boîte de dialogue **Modifier le mot de passe** s’ouvre d’elle-même juste après la connexion et ne peut être fermée qu’une fois un nouveau mot de passe valable défini.
{{% /callout %}}

## Sécurité de connexion {#securite-connexion}
Dans la boîte de dialogue **Sécurité de connexion**, vous gérez deux méthodes de connexion qui complètent votre mot de passe : les **passkeys** et une **application d’authentification (TOTP)**. Le mot de passe est toujours conservé ; un compte sans mot de passe n’existe pas. Le déroulement de la connexion avec ces méthodes est décrit dans [S’inscrire et se connecter]({{% relref "/intro/register#authentification" %}}).
Chaque modification dans cette boîte de dialogue, sauf le renommage d’une passkey, met fin à toutes les autres sessions de navigateur lors de leur prochaine requête. Vous restez connecté dans la session en cours. Vous recevez en outre un avis de sécurité par e-mail qui indique l’événement et l’heure, mais jamais un code ou un secret. Les mots de passe et codes erronés saisis dans cette boîte de dialogue comptent pour le même blocage que les codes erronés lors de la connexion : après cinq erreurs en 15 minutes, {{< app short >}} n’accepte plus de confirmation pour votre compte pendant 15 minutes. Les comptes de démonstration voient l’élément de menu, mais ne peuvent ni enregistrer de passkeys ni activer d’application d’authentification.

### Passkeys {#passkeys}
Une passkey vous connecte sans mot de passe ni second facteur : votre appareil vous vérifie par empreinte digitale, visage ou code PIN. Une passkey est liée à l’adresse de l’instance. Une page de connexion imitée sous une autre adresse ne peut donc pas l’interroger, ce qui la rend plus sûre qu’un mot de passe. Le tableau indique pour chaque passkey le **Nom**, la date **Créé le**, le moment de la **Dernière utilisation** et si elle est **Synchronisée**. Une passkey synchronisée se trouvait lors de l’enregistrement dans un gestionnaire de mots de passe qui la transmet à vos autres appareils ; une passkey non synchronisée n’existe que sur l’appareil sur lequel vous l’avez créée.
Avec **Ajouter une passkey**, vous confirmez d’abord avec votre mot de passe. Tant qu’une application d’authentification est activée, saisissez aussi l’un de ses codes ou un code de récupération. Sous **Nom**, vous nommez la passkey avec 40 caractères au plus, par exemple d’après l’appareil. Votre navigateur demande ensuite l’appareil sur lequel la passkey doit être créée. Si vous annulez cette boîte de dialogue du navigateur, le formulaire reste ouvert sans message d’erreur ; pour un nouvel essai, saisissez à nouveau le mot de passe et, le cas échéant, un nouveau code, car la première confirmation est utilisée. Par défaut, dix passkeys au plus sont possibles par utilisateur.
Avec **Modifier**, vous changez le nom, avec **Supprimer** vous retirez une passkey. Aucune de ces actions ne demande de confirmation par mot de passe, car elle retire tout au plus un accès. Supprimez aussi la passkey dans votre gestionnaire de mots de passe ou sur votre appareil, sinon le navigateur continue de la proposer alors que {{< app short >}} ne l’accepte plus.
Si une remarque apparaît à la place du tableau, les passkeys ne sont pas disponibles sur cette page. Elles supposent que l’administrateur a configuré l’adresse publique de l’instance avec un nom d’hôte et HTTPS et que vous avez ouvert {{< app short >}} sous cette adresse. Les passkeys ne fonctionnent pas via une adresse IP. Si le nom d’hôte de l’instance change, toutes les passkeys enregistrées deviennent inutilisables ; le mot de passe reste valable et vous pouvez enregistrer de nouvelles passkeys sous la nouvelle adresse.
{{% callout note %}}
Une passkey ne protège que les connexions effectuées avec elle. Il reste possible de se connecter avec l’e-mail et le mot de passe. Seule une application d’authentification activée en plus protège votre compte contre un mot de passe volé.
{{% /callout %}}

### Application d’authentification (TOTP)
Une application d’authentification sur votre téléphone génère un nouveau code à six chiffres toutes les 30 secondes. Si elle est activée, {{< app short >}} demande ce code en plus du mot de passe lors de la connexion. Toute application qui prend en charge les codes à usage unique basés sur le temps selon la norme TOTP convient. La boîte de dialogue indique si l’application est **Activée** ou **Non activée** et, pour une application activée, le nombre de **Codes de récupération restants**.
La configuration se fait en quatre étapes :
1. Choisissez **Configurer l’application d’authentification** et confirmez avec votre mot de passe. Si une application est déjà activée, saisissez en plus l’un de ses codes ou un code de récupération.
2. Scannez le code QR affiché avec l’application ou saisissez le **Secret** à la main. L’application enregistre l’entrée sous le nom de l’application et votre adresse e-mail.
3. Saisissez dans les 10 minutes le **Code de l’application d’authentification** actuel et choisissez **Activer**. Passé ce délai, la configuration expire et vous recommencez.
4. {{< app short >}} affiche maintenant dix codes de récupération. Ils ne sont affichés que cette seule fois. Reprenez-les avec **Copier les codes** et conservez-les en lieu sûr, séparément du téléphone.

Chaque code de récupération remplace une fois un code de l’application si vous n’avez pas votre téléphone sous la main. Lorsqu’un code est utilisé, vous recevez un avis de sécurité avec le nombre de codes restants. Un code de l’application ne peut lui aussi être utilisé qu’une fois.
Une application déjà activée reste en vigueur jusqu’à ce qu’une nouvelle configuration soit terminée avec **Activer**. Une configuration annulée ou expirée n’affaiblit donc pas votre protection. Si vous changez de téléphone, configurez simplement l’application à nouveau. Si la configuration a été relancée dans une seconde fenêtre, seul le code QR le plus récent est valable.
Avec **Nouveaux codes de récupération**, vous remplacez tous les codes de récupération précédents, par exemple lorsqu’il n’en reste que peu. Un code actuel de l’application est nécessaire ; un code de récupération n’est pas accepté ici. Les nouveaux codes ne sont eux aussi affichés qu’une fois.
Avec **Désactiver l’application d’authentification**, vous supprimez le second facteur. Votre mot de passe et un code de l’application ou un code de récupération sont nécessaires. Les codes de récupération sont alors également supprimés.
{{% callout warning %}}
Conservez soigneusement les codes de récupération. Une réinitialisation du mot de passe par e-mail ne supprime pas l’application d’authentification. Sans application ni codes de récupération, vous pouvez certes vous connecter avec une passkey si vous en possédez une, mais vous ne pouvez pas désactiver l’application vous-même. Seul un administrateur peut alors supprimer le second facteur, voir [Paramètres des utilisateurs]({{% relref "/admindata/user#second-facteur" %}}).
{{% /callout %}}

## Modifier le pseudonyme et la langue/le pays
Cette boîte de dialogue vous permet d’adapter trois propriétés personnelles. Le **Pseudonyme** comporte entre 2 et 30 caractères et doit être unique dans l’instance ; s’il est déjà attribué, la modification est refusée. Sous **Langue et pays**, vous choisissez la langue de l’interface utilisateur et en même temps la présentation des nombres et des dates usuelle dans le pays. Avec **Propriété des entités visible**, les entrées que vous avez saisies vous-même sont mises en évidence dans les données partagées ; dans les tableaux, elles apparaissent par exemple en gras.
Après l’enregistrement, vous êtes déconnecté. Les modifications s’appliquent à partir de la prochaine connexion.

## Apparence
Sous **Apparence**, vous choisissez si {{< app >}} est affiché en clair ou en sombre. **Clair** et **Sombre** fixent l’affichage. Avec **Système**, {{< app >}} reprend le réglage de votre système d’exploitation et change immédiatement lorsque celui-ci passe par exemple en mode sombre le soir. Sans choix propre, **Système** s’applique. Dans le menu, c’est le réglage choisi qui est coché et non l’affichage visible : avec un système d’exploitation sombre, **Système** reste donc coché.
Le choix est enregistré dans le navigateur et non dans le compte d’utilisateur. Il s’applique donc déjà sur la page de connexion et dans tous les onglets ouverts avec {{< app >}}. Sur un autre appareil ou dans un autre navigateur, **Système** s’applique à nouveau. Les diagrammes ouverts reprennent immédiatement les nouvelles couleurs.

## Jetons d’accès personnels
Cet élément de menu permet de créer des jetons d’accès personnels avec lesquels un programme accède à vos données en lecture. Il est décrit sous [Jetons d’accès personnels]({{% relref "/intro/settings/aiassistant" %}}).

## Exporter les données personnelles
Vous pouvez exporter vos données à tout moment et les utiliser ensuite pour l’importation dans un nouveau schéma de base de données MariaDB de {{< app >}}. Vous pouvez ainsi quitter une instance {{< app short >}} partagée pour **démarrer votre propre instance de {{< app short >}}**, ou traiter et analyser vous-même la base de données ainsi créée avec les outils appropriés.

L’exportation est conçue comme une aide au déménagement : elle contient vos données personnelles ainsi que les données partagées dont elles dépendent. Elle est téléchargée sous forme de fichier ZIP contenant le schéma de base de données vide et vos données sous forme d’instructions SQL. La version de l’instance source doit être identique ou **antérieure** à celle de l’instance cible.

## Supprimer mes données et mon compte d’utilisateur
Vous pouvez supprimer vos données en même temps que votre compte d’utilisateur. Après la confirmation de cette suppression, vous êtes déconnecté de {{< app >}}.

Tant que vous gérez encore d’autres personnes ou partagez vos données avec quelqu’un, la suppression est **bloquée**. Vous devez d’abord dissoudre ces liens. Si, en tant que conseiller, vous gérez des clients indépendants, vous devez d’abord les supprimer ; la procédure est décrite sous [Gérer plusieurs clients]({{% relref "/tenantportfolio/client/managedclients" %}}). Si vous avez donné à une autre personne un accès en lecture à vos propres données, vous devez d’abord révoquer ces partages ; voir [Partager l’accès en lecture à ses propres données]({{% relref "/tenantportfolio/client/sharereadaccess" %}}). Une vue d’ensemble des deux fonctions figure sous [Accès partagé – principes]({{% relref "/tenantportfolio/client/sharedaccess" %}}). Si vous tentez malgré tout la suppression, {{< app >}} vous indique par un message ce qu’il reste à supprimer ou à révoquer.

{{% callout warning %}}
Cette action est irréversible !
{{% /callout %}}
