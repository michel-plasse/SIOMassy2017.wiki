Une application web utilise des bibliothèques communes (pilote mysql, JSTL, javax mail ...)
Plutôt que de les dupliquer sur le serveur d'applications, on peut les partager en les plaçant dans le répertoire "lib" de tomcat.

Pour ce faire, je décoche les fichiers indiqués dans l'onglet library du projet. Ainsi,lorsque je générerai le fichier war, les bibliothèques ne seront pas contenues dedans.

Depuis l'interface manager de tomcat, je sélectionne le fichier war du projet Netbeans puis je l'envoie.

Le service est ainsi déployé.