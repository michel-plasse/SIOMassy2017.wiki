### Gérer les Qcm (formateur)

## Scénario utilisateur

En tant que Formateur<br/>
il m'est possible de créer un Qcm<br/>
si bien que les élèves peuvent ensuite le passer et évaluer leurs connaissances.

## Tests fonctionnels

1. Un formateur (une fois connecté/identifié) peut créer un Qcm, il renseigne alors l'intitulé et le module (matière) associé.
2. Il peut ensuite ajouter une série de questions/réponses (à chaque ajout la question est conservée en BDD et affichée au dessus du formulaire).
Pendant l'édition, une question peut être supprimée.

3. Il est nécessaire de "valider" le Qcm pour qu'il puisse être visible et réalisé par les élèves.
4. Il est également possible de ne pas le valider dans l'immédiat, et de revenir plus tard sur l'édition des questions.
5. Une fois validé, un qcm ne peut plus être ni édité ni supprimé.

6. Un Qcm peut être archivé, il disparaitra alors de la liste des qcm créés.

7. Les Qcm archivés ne peuvent plus être passés par les élèves, mais les élèves l'ayant déjà réalisé peuvent toujours consulter leurs réponses.

8. Dans son espace, le formateur a accès à la liste des qcms créés.


***

### Passer un Qcm (élève)

## Scénario utilisateur

En tant qu'élève<br/>
il est possible de passer un Qcm<br/>
si bien qu'il est possible d'évaluer ses connaissances sur un thème donné.

## Tests fonctionnels

1. Un élève (une fois connecté/identifié) peut passer un qcm.
2. Les réponses données ne sont envoyées/conservées qu'après validation.
3. Une fois le qcm terminé (validé), l'élève accède aux réponses et à sa note (pourcentage de rép juste).
4. Un Qcm ne peut être passé qu'une seule fois, si jamais l'élève essaye de repasser celui ci, il sera automatique redirigé vers sa page de résultat.
5. un élève ne peut voir/passer uniquement les qcm valides et non archivés. 
6. Si l'élève avait passé un qcm, désormais archivé, il peut tjs accéder à ses résultats.