**Objectif :**

Permettre aux utilisateurs (apprenants et enseignants) de s'inscrire, de se connecter, de récupérer un mot de passe perdu..

**Questions au client :**

- Inscriptions ouvertes ou fermées (via URL ou code d'invitation ?) ?
- Inscription séparée pour les deux types de profils (apprenants et enseignants) ?
- Connection séparée pour les deux types de profils (apprenants et enseignants) ?
- Quel mode de récupération du mot de passe ? (mail, téléphone, app mobile..)
- Quels informations à demander durant l'inscription ?
- Autres profils ? (parents par exemple)
- Condition générale d'utilisation, législation

**Composants à développer :**

- Eléments de formulaire (input, checkbox, bouton)
- Modale formulaire

## User stories

### • <u>En tant que</u> utilisateur, <u>je veux</u> accéder au formulaire d'inscription <u>afin</u> de m'inscrire:
**Etant donné que** j'arrive sur la page de connexion, je vois un formulaire de connexion, deux boutons ("Se connecter" et "S'inscrire") et un lien "Mot de passe oublié ?"

**Quand** je clique sur le bouton "S'inscrire".

**Alors** j'arrive sur un second formulaire avec plusieurs champs ("Identifiant", "Mot de passe", "Confirmer mot de passe", "email", accepter les CGU..).

### • <u>En tant que</u> apprenant, <u>je veux</u> m'inscrire au site <u>afin</u> d'y accéder:
**Etant donné que** je suis sur le formulaire d'inscription qui contient plusieurs champs ("Identifiant", "Mot de passe", "Confirmer mot de passe", "email", accepter les CGU..).

**Quand** je remplis correctement ces champs puis que j'appuie sur le bouton de confirmation.

**Alors** je vois sur mon écran que mon inscription a bien été prise en compte, et je reçois un mail me confirmant mon inscription sur le service.

### • <u>En tant que</u> enseignant, <u>je veux</u> m'inscrire au site <u>afin</u> d'y accéder:
**Etant donné que** je suis sur le formulaire d'inscription qui contient plusieurs champs ("Identifiant", "Mot de passe", "Confirmer mot de passe", "email", accepter les CGU..).

**Quand** je remplis correctement ces champs, que je coche la case "Je suis un enseignant" puis que j'appuie sur le bouton de confirmation.

**Alors** je vois sur mon écran que ma demande d'inscription a bien été prise en compte, et je recevrais un mail me confirmant mon inscription sur le service dès qu'un administrateur l'aura validé.

### • <u>En tant que</u> utilisateur, <u>je veux</u> me connecter au site <u>afin</u> d'y accéder:
**Etant donné que** j'arrive sur la page de connexion, je vois un formulaire de connexion, deux boutons ("Se connecter" et "S'inscrire") et un lien "Mot de passe oublié ?"

**Quand** je remplis correctement les deux champs du formulaire ("identifiant" et "mot de passe")

**Alors** j'arrive sur la page principale de l'application, en étant connecté.

### • <u>En tant que</u> utilisateur, <u>je veux</u> accéder au formulaire de récupération de mot de passe <u>afin</u> de le réinitialiser:
**Etant donné que** j'arrive sur la page de connexion, je vois un formulaire de connexion, deux boutons ("Se connecter" et "S'inscrire") et un lien "Mot de passe oublié ?"

**Quand** je clique sur le lien "Mot de passe oublié ?"

**Alors** j'arrive sur un nouveau formulaire avec un champ pour rentrer son email et un bouton.

### • <u>En tant que</u> utilisateur, <u>je veux</u> récupérer mon mot de passe <u>afin</u> de me connecter :
**Etant** donné que je suis sur le formulaire de récupération de mot de passe.

**Quand** je remplis correctement le champ email et que je clique sur le bouton de confirmation.

**Alors** je vois sur mon écran que mon inscription a bien été prise en compte, et je reçois un mail avec un lien pour modifier mon mot de passe.

### • <u>En tant que</u> utilisateur, <u>je veux</u> modifier mon mot de passe <u>afin</u> de le rendre plus sûr:
**Etant donné que** j'ai reçu un mail avec un lien pour modifier mon mot de passe, que j'ai cliqué dessus et que je suis maintenant devant un formulaire avec deux champs ("Nouveau mot de passe", "Confirmer le mot de passe") et un bouton.

**Quand** je remplis correctement les champs et que je clique sur le bouton de confirmation.

**Alors** je vois sur mon écran que mon changement de mot de passe a bien été pris en compte, et je suis de retour sur la page de connexion.

## Diagramme cas d'usage
<img src="https://raw.githubusercontent.com/JyjyStudio/Learn-Home-P10/b3f0a4a345692a81b9425c8712a979e538d57478/Diagramme%20cas%20usage%20page%20connexion.drawio.svg" alt="diagramme de cas d'usage de la page de connexion"/>