1. Dans "modifier les variables d'environnement pour ce système" :
- Cliquer sur Variables d'environnement
- Cliquer sur "Nouvelle"
- Nom de variable = java_home
- Valeur de la variable = path du jdk. Ex : "C:\Program files\Java\jdk..."

2. Dans le repertoire tomcat \ conf
- Modifier le fichier "tomcat-users.xml"
- Y ajouter un role, un rolename, un username et un password.
Ex : <role rolename="tomcat"/>
     <role rolename="manager-gui"/>
     <user username="tomcat" password="tomcat" roles="tomcat, manager-gui"/>

3.  Dans cmd :
- Se rendre dans le repertoire tomcat \ bin
- Lancer la commande startup.bat

-- Le serveur est actif --

4.  Dans localhost:8080/manager :
- Rentrer le nom d'utilisateur et le mot de passe.
- Dans la rubrique "Deployer" ajouter le fichier war de notre projet qui
se trouve dans le repertoire "dist" à la racine du projet.
- si ce fichier n'existe pas ou si il faut le mettre à jour il est possible
d'utiliser la commande "Clean and build" dans Netbeans.