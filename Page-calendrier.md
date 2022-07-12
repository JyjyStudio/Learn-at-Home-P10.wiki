**Objectif :**

Page de calendrier, sur laquelle s’affichent les différents événements, rendez-vous de l’utilisateur. Permet également aux enseignants de créer des événements

**Questions au client :**

- Les étudiants peuvent-ils créer des événements ?
- Les dates de rendu des tâches apparaissent ?

**Composants à développer :**

- Calendrier + navigation calendrier
- Composant événement
- Modale création événement
- Sidebar

## User stories
### • En tant qu'utilisateur, je veux lire mes évènements du mois afin de m'organiser:
**Etant** sur la page calendrier

**Alors** tout mes événements du mois s'affiche sur le calendrier

### • En tant qu'utilisateur, je veux voir mes événements d'un autre mois afin de me repérer:
**Etant** sur la page calendrier

**Quand** je clique sur le bouton suivant ou précédent en haut du calendrier, de part et d'autre du nom du mois en cours

**Alors** le calendrier me montre les événements d'un mois différent

### • En tant qu'enseignant, je veux accéder à la création d'évènement afin d'organiser une réunion:
**Etant** sur la page calendrier

**Quand** je clique sur le bouton "Créer un évènement"

**Alors** une modale s'ouvre avec un formulaire pour créer un événement et un bouton de confirmation

### • En tant qu'enseignant, je veux créer un événement afin d'organiser une réunion:
**Etant** sur la modale création d'événement

**Quand** je remplis les champs obligatoires du formulaire et que je clique sur le bouton de confirmation

**Alors** je suis de retour sur le calendrier, et l'événement apparait à la date prévue

### • En tant qu'enseignant, je veux inviter des personnes à un événement afin d'organiser une réunion:
**Etant** sur la modale création d'événement

**Quand** je remplis les champs obligatoires du formulaire, j'ajoute les adresses mails / identifiants des étudiants à inviter dans le champ "Invitations", et que je clique sur le bouton de confirmation

**Alors** je suis de retour sur le calendrier, et l'événement apparait à la date prévue avec les invités

### • En tant qu'utilisateur, je veux supprimer un événement afin qu'il ne s'affiche plus:
**Etant** sur la page calendrier

**Quand** je clique sur l'icone corbeille d'un événement et que je confirme

**Alors** je suis de retour sur le calendrier, et l'événement a disparu

## Diagramme cas d'usage

<img src="https://raw.githubusercontent.com/JyjyStudio/Learn-Home-P10/01e6f7e51ab01317029cecf567753ace86779b9f/Diagrame%20cas%20usage%20page%20calendrier.drawio.svg" alt="diagramme page calendrier"/>