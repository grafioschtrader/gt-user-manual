---
title: "S’inscrire et se connecter"
date: 2026-12-07T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
{{< app short >}} est une **application web multi-mandants** dont l’utilisation nécessite une inscription avec quelques informations. Chaque session d’utilisateur exige en outre une connexion avec l’**e-mail** et le **mot de passe** ou avec une **passkey**.

## S’inscrire
Pour s’inscrire, l’utilisateur remplit les champs de deux boîtes de dialogue : la première pour ses propres données, la seconde pour les données du client. Entre les deux, il confirme un e-mail et se connecte pour la première fois à {{< app short >}}. L’inscription se termine par la boîte de dialogue de connexion.

{{< mermaid >}}
sequenceDiagram
    autonumber
    participant Utilisateur
    participant A as Formulaire de connexion
    participant R as Formulaire d’inscription
    participant K as Formulaire client
    participant Backend
    Utilisateur->>A: Choisit S’inscrire
    A-->>R: Redirection
    Utilisateur->>R: Inscrire l’utilisateur
    R-->>Backend: Vérifier la saisie
    Backend-->>Utilisateur: E-mail avec URI de confirmation
    Utilisateur->>Backend: Confirme l’URI
    Backend-->>Utilisateur: Redirection vers le formulaire de connexion
    Utilisateur->>A: L’utilisateur se connecte
    A-->Backend: Vérifier l’authentification
    Backend-->>Utilisateur: Redirection vers le formulaire client
    Utilisateur->>K: Saisir le client
    K-->>Backend: Vérifier la saisie
    Backend-->>A: Redirection vers le formulaire de connexion
{{< /mermaid >}}

### Propriétés
- **Pseudonyme** : ce pseudonyme est unique par instance {{< app short >}}, faute de quoi vous ne pourriez pas être distingué des autres utilisateurs.
- **E-mail** : l’adresse doit être unique dans l’instance {{< app short >}}, faute de quoi {{< app short >}} ne pourrait pas vous distinguer des autres utilisateurs.

## Se connecter
Vous pouvez vous **connecter** plusieurs fois à {{< app short >}}, même avec le même navigateur web. Il vous incombe toutefois de veiller à ce que les vues de l’interface affichent l’état actuel : le **backend** ne transmet pas les modifications d’une **session d’utilisateur** aux autres sessions.

## Authentification et sécurité
{{< app short >}} utilise un JSON Web Token (JWT). Ce JWT a une durée de validité que l’administrateur fixe dans les [paramètres globaux]({{% relref "/admindata/globalsettings" %}}). Le JWT n’est pas renouvelé automatiquement : une fois la durée écoulée, l’utilisateur doit se reconnecter. Elle ne devrait donc pas être trop courte ; nous recommandons 1440 minutes, soit 24 heures. Le JWT est conservé dans la mémoire de session du navigateur web, qui est effacée lors de la déconnexion ou de la fermeture du navigateur. Pour protéger le JWT contre le vol, **déconnectez-vous** ou fermez le navigateur web.

La modification du mot de passe ou d’une autre méthode de connexion met fin à toutes les autres sessions de navigateur lors de leur prochaine requête. Vous restez connecté dans la session où vous effectuez la modification. Une connexion WebSocket déjà ouverte subsiste jusqu’à sa reconnexion.

## Mot de passe oublié {#mot-de-passe-oublie}
Sur la page de connexion, choisissez **Mot de passe oublié**, saisissez votre adresse e-mail et choisissez **Demander un code de réinitialisation**. Si le compte y a droit, vous recevez un e-mail avec un code utilisable une seule fois. La réponse affichée ne révèle pas si une adresse est enregistrée. Les comptes non confirmés et les comptes de démonstration ne peuvent pas utiliser cette fonction.
L’e-mail contient toujours un code à copier. Si l’administrateur a configuré l’adresse publique sous `g.public.base.url`, il contient en plus un lien. Ouvrez le lien ou saisissez le code sur la page de réinitialisation. Saisissez le nouveau mot de passe sous **Nouveau mot de passe** et **Confirmer le nouveau mot de passe**, puis choisissez **Réinitialiser le mot de passe**. La règle de mot de passe de l’instance s’applique ici aussi. Le code est valable 30 minutes. Une nouvelle demande dans les cinq minutes n’envoie pas de second e-mail ; le premier code reste valable. Ensuite, une nouvelle demande remplace l’ancien code.
Une réinitialisation réussie met fin à toutes les sessions de navigateur et révoque tous les jetons d’accès personnels ainsi que les autorisations de vos assistants d’IA. Elle supprime aussi tous les [appareils de notifications push]({{% relref "/intro/settings#pushdevices" %}}), afin qu’un appareil enregistré par quelqu’un d’autre ne reçoive plus de notifications ; activez ensuite à nouveau vos propres appareils. Connectez-vous avec le nouveau mot de passe et reconnectez les assistants dont vous avez besoin. Vous recevez un avis de sécurité par e-mail. La réinitialisation ne lève pas un blocage dû au dépassement des limites d’utilisation ou de sécurité.

La réinitialisation ne modifie que le mot de passe. Une application d’authentification activée, les codes de récupération et vos passkeys sont conservés ; après la réinitialisation, la connexion demande donc toujours le code de l’application.

## Authentification {#authentification}
Chaque compte a un mot de passe avec lequel vous vous connectez, avec votre adresse e-mail. L’administrateur peut imposer une force minimale du mot de passe, voir [paramètres globaux]({{% relref "/admindata/globalsettings" %}}). Dans la boîte de dialogue [Sécurité de connexion]({{% relref "/intro/settings#securite-connexion" %}}) sous **Paramètres**, vous pouvez en plus enregistrer des passkeys et activer une application d’authentification comme second facteur. Le diagramme suivant montre ce que demande la connexion.
{{< mermaid >}}
flowchart TD
    A[Page de connexion] --> B{Méthode de connexion}
    B -->|Se connecter avec une passkey| C[L’appareil confirme par empreinte, visage ou PIN]
    C --> Z[Connecté]
    B -->|E-mail et mot de passe| D{Application d’authentification activée ?}
    D -->|Non| Z
    D -->|Oui| E[Saisir le code de l’application ou un code de récupération]
    E --> Z
{{< /mermaid >}}

### Se connecter avec une passkey
Lorsqu’une passkey est possible, la page de connexion affiche le bouton **Se connecter avec une passkey**. Vous ne saisissez pas d’adresse e-mail : le navigateur propose les passkeys enregistrées pour cette instance, et votre appareil vous vérifie par empreinte digitale, visage ou code PIN. La connexion est alors terminée ; ni mot de passe ni code de l’application d’authentification ne sont demandés. Si vous annulez la boîte de dialogue du navigateur, aucun message d’erreur n’apparaît.
Le bouton est absent si le navigateur ne prend pas en charge les passkeys ou si {{< app short >}} n’est pas ouvert sous son adresse publique avec un nom d’hôte, par exemple via une adresse IP. Une connexion avec une passkey ne vérifie pas si votre mot de passe respecte encore la règle actuelle ; cela se fait lors de la prochaine connexion avec le mot de passe. Si votre compte est bloqué en raison de limites dépassées, connectez-vous avec votre e-mail et votre mot de passe ; ce n’est que là que vous pouvez demander sa libération.

### Second facteur
Si une application d’authentification est activée, le champ **Code d’authentification ou code de récupération** apparaît après l’e-mail et le mot de passe. L’e-mail et le mot de passe restent remplis ; vous ajoutez le code à six chiffres de l’application ou l’un de vos codes de récupération et choisissez à nouveau **Se connecter**. Les espaces et les traits d’union dans le code ne jouent aucun rôle. Chaque code n’est valable qu’une fois. Si la connexion doit être répétée avec une remarque, par exemple pour une demande de libération, saisissez un nouveau code, car le premier a déjà été utilisé.

### Attaque par force brute
Après **5** tentatives de connexion échouées depuis la même adresse IP, le backend n’accepte plus de tentative de connexion de cette adresse IP pendant un certain temps.
Les codes erronés du second facteur sont en revanche comptés par compte et ne bloquent pas l’adresse IP. Après cinq codes erronés en 15 minutes, {{< app short >}} n’accepte plus de code pour ce compte pendant 15 minutes. Un code correct remet le compteur à zéro.
