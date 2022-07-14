**Objectif :**

Page de tâches, sur laquelle s’affichent les tâches d'un utilisateur et où les enseignants peuvent créer de nouvelles tâches pour leurs apprenants.

**Questions au client :**

- Quelles informations contiennent les tâches ? (Priorité ? Tags ? Ressources ?)
- Quelles modifications possibles une fois crées ?
- Que se passe t'il quand la deadline est dépassée ?

**Composants à développer :**

- tâches
- modale + formulaire création de tâche
- Sidebar 

## User stories

### • En tant qu'utilisateur, je veux voir toutes mes tâches afin de m'organiser:
**Etant** sur la page tâches

**Alors** toutes mes tâches s'affichent, avec leur description et la deadline

### • En tant qu'enseignant, je veux ouvrir le formulaire de création de tâche afin d'en créer une nouvelle:
**Etant** sur la page tâches

**Quand** je clique sur le bouton "Nouvelle tâche"

**Alors** une modale s'ouvre avec le formulaire de création de tâche

### • En tant qu'enseignant, je veux créer une tâche pour moi afin de m'en souvenir:
**Etant** sur la modale formulaire de création de tâche

**Quand** je remplis le formulaire correctement, puis que je clique sur le bouton de confirmation

**Alors** la modale se ferme, et la nouvelle tâche apparait sur la page tâche

### • En tant qu'enseignant, je veux créer une tâche pour des apprenants afin qu'ils sachent ce qu'ils ont a faire:
**Etant** sur la modale formulaire de création de tâche

**Quand** je remplis le formulaire correctement, j'ajoute les adresses mails / identifiants des étudiants à inviter dans le champ "Invitations", et que je clique sur le bouton de confirmation

**Alors** la modale se ferme, et la nouvelle tâche apparait sur la page tâche avec les invités

### • En tant qu'enseignant, je veux supprimer une tâche afin de mettre a jour la liste des taches:
**Etant** sur la page tâches

**Quand** je clique sur l'icone corbeille d'une tâche et que je confirme

**Alors** je suis de retour sur la page de tâches, et la tâche a disparu

## Diagramme cas d'usage
<img src="https://raw.githubusercontent.com/JyjyStudio/Learn-at-Home-P10/7630efc1f9ca6c2b5549746c77e3d4c2382315c7/Diagramme%20cas%20usage%20page%20taches.drawio.svg" alt="Diagramme cas d'usage de la page des taches"/>