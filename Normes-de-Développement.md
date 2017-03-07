# Normes de développement  

## Documentation :  
Les méthodes seront précédées par leur description générée en Javadoc, remplie dûment afin de faciliter leur compréhension.  

## Règles de nommage :   
Les classes seront nommées en suivant la notation Pascal, les méthodes, interfaces et variables quant à elles suivront la notation camelCase. Ces dernières ne contiendront ni chiffres ni caractères d’alphabets étendus (lettres accentués) ni caractères de ponctuation (trait d’union, ...).  
Les méthodes décriront clairement leur utilité en étant nommée par un verbe d’action voire un groupe verbal.   
Les méthodes accesseurs et mutateurs, qui permettent de récupérer et affecter les valeurs de variables, seront préfixées de get ou set suivi du nom de la variable.  
Les contrôleurs seront nommées selon leur fonction suffixés de « Servlet », ils suivront la notation camelCase.  
Les .jsp seront également nommées selon la notation camelCase.
Les constantes devront être en majuscule.   

## Structuration du code :   
Le modèle MVC sera exprimé au travers de trois packages, « controller », « model » et « dao ».   
Les classes de DAO seront affixées du mot « Home » et seront rangées dans un package « dao ». Les pages .jsp seront placées dans un dossier « JSP », les pages html dans un dossier « HTML » et les multimédias sous forme d’image dans le dossier « image ».   

## Test unitaires :   
Les classes servant aux tests devront être nommées selon leur classe suffixée de « Test ».