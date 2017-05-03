# Deux choix pour stocker un formateur :

### Un formateur est une personne, conceptuellement, le formateur hérite de la table personne.

# Créer une table formateur qui prend un id_personne comme clé primaire et étrangère.

### Intérêt : 
- Cela exprime naturellement les contraintes d'intégrités sur les actions que peut effectuer un formateur.
- L'intégrité est vérifiée par des clés étrangères.

### Inconvénient :
- Il faudra faire une jointure pour savoir si une personne est formateur.
Pour palier à cet inconvénient nous créerons une vue qui sera "membre".

# Créer un booléen "est_formateur" dans la table personne.

### Intérêt :
- Pas de jointure à créer.

### Inconvénient :
- pour s'assurer qu'un projet ou une évaluation seront données par un formateur, il faudra créer les déclencheurs "before INSERT projet" et "before UPDATE projet", pareil pour évaluation.
