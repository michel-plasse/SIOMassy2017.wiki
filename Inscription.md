# En tant que **visiteur** je peux _m'inscrire sur le site_ afin de postuler pour une formation.

## Champs : 
1. Nom.
1. Prénom
1. Adresse (numéro de rue, rue, code postal, ville, pays).
1. E-mail.
1. Numéro de téléphone.
1. Mot de passe.
1. Confirmation du mot de passe.
1. Bouton 'valider'.

## Tests : 
1. L'e-mail ne doit pas déjà être utilisée par un candidat.
1. Les champs doivent êtres remplis comme tel :  
Nom, prénom (_pas de chiffre, pas de caractères spéciaux sauf accents, tiret et apostrophe_).  
Adresse : numéro de rue (_chiffres uniquement_), rue (_pas de chiffre, pas de caractères spéciaux sauf accents, tiret et apostrophe_), code postal (_chiffres uniquement_), ville (_pas de chiffre, pas de caractères spéciaux sauf accents, tiret et apostrophe_)).  
E-mail (_@ et . nécessaires_).  
Numéro de téléphone (_chiffres uniquement_).  
Mot de passe (_doit contenir au moins une majuscule, un chiffre et un caractère spécial, doit faire 8 caractères minimum_).  

1. Les champs nom, prénom, e-mail et mot de passe sont obligatoires.  

1. En cas de succès de création du compte, le candidat est redirigé vers son espace personnel.  

1. Un e-mail de confirmation est envoyé suite à la création du compte.