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
(voir le résultat UML sur <a href="http://www.plantuml.com/plantuml">http://www.plantuml.com/plantuml</a>)