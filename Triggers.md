# Trigger candidature
````
DELIMITER $$
DROP TRIGGER IF EXISTS candidature_before_insert_trigger$$
CREATE TRIGGER candidature_before_insert_trigger 
BEFORE INSERT ON candidature
FOR EACH ROW
BEGIN
  DECLARE v_est_ouverte BOOLEAN;
  DECLARE v_msg varchar(45);
  SELECT est_ouverte INTO v_est_ouverte FROM session_formation WHERE id_session=New.id_session;
  IF v_est_ouverte <> true THEN
    SET v_msg = CONCAT('Session ',New.id_session,' non ouverte');
    SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT=v_msg, MYSQL_ERRNO=3000;
  END if;
END$$

````
***
# Trigger session_formation
````
DELIMITER $$

DROP TRIGGER IF EXISTS before_insert_session$$
Create trigger before_insert_session before insert
ON session_formation FOR each row
BEGIN
	declare v_msg varchar(400);
    IF New.date_debut > New.date_fin THEN
		SET v_msg = CONCAT('nouvelle Session non créée, erreur sur les dates');
		SIGNAL SQLSTATE '45000'
		SET MESSAGE_TEXT=v_msg, MYSQL_ERRNO=3001;
	END IF;
END $$
````
***
# Trigger note
````
DELIMITER $$

DROP TRIGGER IF EXISTS auto_insert_notes$$
Create trigger auto_insert_notes
AFTER INSERT ON evaluation
FOR EACH ROW
BEGIN
    DECLARE est_termine BOOLEAN DEFAULT FALSE;
    DECLARE v_id_personne INT;
	-- Trouver les etudiants evalues
    DECLARE lignes CURSOR FOR 
    SELECT id_personne 
    FROM candidature
    WHERE id_session = NEW.id_session AND id_etat_candidature=6; -- inscrit
	-- Boucler sur ces etudiants
    OPEN lignes;
    BEGIN
		-- Sortir du bloc BEGIN quand on atteind la fin du curseur
		DECLARE EXIT HANDLER FOR NOT FOUND SET est_termine = TRUE;
		REPEAT
			-- Recuperer les etudiants ligne a ligne
			FETCH lignes INTO v_id_personne;
            -- Inserer la note de cet etudiant
			INSERT INTO note(id_evaluation, id_personne) VALUES(NEW.id_evaluation, v_id_personne);
		UNTIL est_termine
        END REPEAT;
	 END;
	 CLOSE lignes;
END $$
````
***
# Triggers Inscription

````
DELIMITER $$
DROP TRIGGER IF EXISTS personne_before_insert_trigger$$
CREATE TRIGGER personne_before_insert_trigger BEFORE INSERT ON personne
FOR EACH ROW 
BEGIN 
	IF (NEW.email REGEXP '^[A-Z0-9._%-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$') = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le email doit être de la forme un.nom@un.domaine.',
		 MYSQL_ERRNO = 3001;
	END IF;
	IF (NEW.no_tel REGEXP '^0[0-9]{9}$' ) = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le numéro de téléphone doit être composé de 10 chiffres (ex : 0123456789).',
		 MYSQL_ERRNO = 3003;
	END IF; 
	IF (NEW.prenom REGEXP '^[-\'a-zA-ZàèìòùÀÈÌÒÙáéíóúýÁÉÍÓÚÝâêîôûÂÊÎÔÛãñõÃÑÕäëïöüÿÄËÏÖÜŸçÇßØøÅåÆæœ]+$' ) = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le prénom doit contenir uniquement des lettres, - ou ''.',
		 MYSQL_ERRNO = 3005;
	END IF; 
	IF (NEW.nom REGEXP '^[-\'a-zA-ZàèìòùÀÈÌÒÙáéíóúýÁÉÍÓÚÝâêîôûÂÊÎÔÛãñõÃÑÕäëïöüÿÄËÏÖÜŸçÇßØøÅåÆæœ]+$' ) = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le nom doit contenir uniquement des lettres, - ou ''',
		 MYSQL_ERRNO = 3006;
	END IF; 
END$$

DROP TRIGGER IF EXISTS personne_before_update_trigger$$
CREATE TRIGGER personne_before_update_trigger BEFORE UPDATE ON personne
FOR EACH ROW 
BEGIN 
	IF (NEW.email REGEXP '^[A-Z0-9._%-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$') = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le email doit être de la forme un.nom@un.domaine.',
		 MYSQL_ERRNO = 3001;
	END IF;
	IF (NEW.no_tel REGEXP '^0[0-9]{9}$' ) = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le numéro de téléphone doit être composé de 10 chiffres (ex : 0123456789).',
		 MYSQL_ERRNO = 3003;
	END IF; 
	IF (NEW.prenom REGEXP '^[-\'a-zA-ZàèìòùÀÈÌÒÙáéíóúýÁÉÍÓÚÝâêîôûÂÊÎÔÛãñõÃÑÕäëïöüÿÄËÏÖÜŸçÇßØøÅåÆæœ]+$' ) = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le prénom doit contenir uniquement des lettres, - ou ''.',
		 MYSQL_ERRNO = 3005;
	END IF; 
	IF (NEW.nom REGEXP '^[-\'a-zA-ZàèìòùÀÈÌÒÙáéíóúýÁÉÍÓÚÝâêîôûÂÊÎÔÛãñõÃÑÕäëïöüÿÄËÏÖÜŸçÇßØøÅåÆæœ]+$' ) = 0 THEN 
	  SIGNAL SQLSTATE '45000'
		 SET MESSAGE_TEXT = 'Le nom doit contenir uniquement des lettres, - ou ''',
		 MYSQL_ERRNO = 3006;
	END IF; 
END$$

````