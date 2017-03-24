## Scénario utilisateur
En tant que membre,<br/>
je peux _ajouter ou modifier ma photo<br/>
pour être reconnu plus facilement.

### Tests fonctionnels
1. La taille de la photo transmise ne doit pas dépasser 1 Mo
1. L'application compresse sur le serveur la photo en-deça de 80 ko
1. L'application normalise la photo à 300 pixels de large et au maximum 400 de haut.
1. La photo est sauvée en jpg
1. La photo est nommée prenom_nom_email.jpg, sans caractères accentués et en minuscule.
1. La photo apparait dans le trombinoscope des sessions de formation auxquelles le membre appartyient, si c'est un étudiant.