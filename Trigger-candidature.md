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