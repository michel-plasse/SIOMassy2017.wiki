## Diagramme de séquence
<pre>
@startuml
[*] --> 1_reçu
1_reçu --> 4_refusé
1_reçu --> 2_convoqué
2_convoqué --> 3_accepté
2_convoqué --> 4_refusé
2_convoqué --> 5_attente
5_attente --> 3_accepté
3_accepté --> 6_inscrit
6_inscrit --> [*]
4_refusé --> [*]
@enduml
</pre>
<img src="http://www.plantuml.com/plantuml/png/YzQALT3LjLCmZ2zAFRoyb0jAWyLCWEoqqkB3Ar54ZUAJy_FAyWjBWU98RB2SSNnYSd9gGGaMAOHXw3AcyOab9Qbv9QbSS1QwOGWcMCOiFZElEBaeiuGBpWABHsl5Si7jWOa00000">
<br>
(voir le résultat UML sur <a href="http://www.plantuml.com/plantuml">http://www.plantuml.com/plantuml</a>)