##A ajouter dans la procédure :
delimiter §

DROP PROCEDURE IF EXISTS agriote2017 §

CREATE PROCEDURE agriote_2017()
BEGIN
  -- Désactiver contraintes de clé étrangère
  SET FOREIGN_KEY_CHECKS = 0;
  -- Vider les tables en repositionnant à 1 leur auto-incrément
  TRUNCATE TABLE etat_candidature;
  TRUNCATE TABLE candidature;
  TRUNCATE TABLE session_formation;
  TRUNCATE TABLE formation;
  TRUNCATE TABLE personne;
  
  -- Réasactiver contraintes de clé étrangère
  SET FOREIGN_KEY_CHECKS = 1;

### Pour "Inscription" :  

INSERT INTO personne (id_personne, nom, prenom, email, no_rue, rue, code_postal, ville, pays, mot_de_passe) VALUES  
(1, 'Leto','Elias','leto@yahoo.com',12,'rue du chat',75001,'Paris','France','Jesuisunchat123!'),  
(2, 'Yuuki', 'Gertrude', 'gyuuki@wanadoo.fr', 16, 'avenue des papillons', 69000, 'Lyon', 'France', 'Jaimelaneige345?'),  
(3, 'Scout', 'Luke', 'vader@lycos.fr', 29, 'boulevard du tank', 89000, 'Auxerre', 'France', 'Jesuistonpère99/'),  
(4, 'Bond', 'Julie', 'pasjamesbond@free.fr', 5, 'chemin de la voiture', 89100, 'Sens', 'France', 'Jesuis1espion!'),  
(5, 'Loganlapointe', 'Bob', 'bob@viril.com', 26,'rue des chats', 75029, 'Meow', 'Irlande', 'Jaimeleschats777-'),  
(6, 'Titteh', 'Serena', 'des@tits.com', 8, 'chemin des voisins', 59000, 'Lille', 'France', 'adri1cestpourTOI?'),  
(7, 'Luc', 'Lana', 'blblblbl@essef.com', 18,'avenue du derrière', 14360, 'Trouville', 'Thailande', 'Jaimelestomates888!'),  
(8, 'Dicoco', 'Margeriti', 'bgpenne@caramail.fr', 69, 'boulevard du chemin', 40100, 'Bologne', 'Italie', '+grandde14cm');  

### Pour "Statut de la candidature" :     

INSERT INTO etat_candidature (id_etat_candidature, libelle) VALUES  
(1,"reçu"),  
(2,"convoqué"),  
(3,"accepté"),  
(4,"refusé"),    
(5,"liste d'attente"),  
(6,"inscrit");  


### Pour "lister les sessions"  


INSERT INTO `agriote2017`.`formation` (`id_formation`, `nom`, `description`) VALUES ('1', 'BTS SIO', 'le bts de l''amour');  
INSERT INTO `agriote2017`.`formation` (`id_formation`, `nom`, `description`) VALUES ('2', 'BTS SLIP', 'la formation qu\'il te faut !');  
INSERT INTO `agriote2017`.`session` (`id_session`, `id_formation`, `date_debut`, `date_fin`, `lieu`, `est_ouverte`) VALUES ('', '1', '2017-05-01', '2018-04-15', 'MASSY', '1');  
INSERT INTO `agriote2017`.`session` (`id_session`, `id_formation`, `date_debut`, `date_fin`, `lieu`, `est_ouverte`) VALUES ('', '1', '2016-06-01', '2017-05-08', 'MASSY', '0');

### Pour "candidature" 

INSERT INTO candidature (id_personne, id_session, id_etat_candidature) VALUES 
   (1, 1, 1),
   (2, 1, 2),
   (3, 1, 3),
   (4, 1, 4),
   (5, 1, 5),
   (6, 1, 6),
   (1, 2, 4);
   
### Pour "lister les sessions"