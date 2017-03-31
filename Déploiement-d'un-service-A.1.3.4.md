## Déploiement de l'application
Une application Web Java est totalement encapsulée dans un fichier war (Web archive) qui contient les classes et les jsp compilées ainsi que les éléments statiques (images, javascript, css etc.) 
Déployer consiste à envoyer cette archive du poste de développement au serveur de développement.

## Configuration
L'application est déployée sur le serveur de développement : http://pcf306-009.vilgenis.massy, sur un serveur tomcat 8.0.27 (utilisateur tomcat, mot de passe tomcat)<br>
Elle est accessible via : http://pcf306-009.vilgenis.massy:8080/SIOMassy2017.<br>
La base de données MySQL 5.6.17 se gère via : http://pcf306-009.vilgenis.massy/phpmyadmin.

## Pour déployer l'application :
Accéder à l'interface manager de tomcat : http://pcf306-009.vilgenis.massy/manager.<br>
Depuis l'interface manager de tomcat, je sélectionne le fichier war du projet Netbeans (répertoire dist)  puis je l'envoie.

Le service est ainsi déployé.

## Optimisation
Une application Web utilise des bibliothèques communes (pilote mysql, JSTL, javax mail ...)
Plutôt que de les dupliquer sur le serveur d'applications, on peut les partager en les plaçant dans le répertoire "lib" de tomcat.

Pour ce faire, je décoche les fichiers indiqués dans l'onglet library du projet. Ainsi,lorsque je générerai le fichier war, les bibliothèques ne seront pas contenues dedans.

