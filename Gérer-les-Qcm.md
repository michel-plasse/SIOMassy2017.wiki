## Scénario utilisateur

En tant que Formateur<br/>
il m'est possible de créer un Qcm<br/>
si bien que les élèves peuvent ensuite le passer et évaluer leurs connaissances.

## Tests fonctionnels

1. Un formateur (une fois connecté/identifié) peut créer un Qcm, il renseigne alors l'intitulé et le module (matière) associé.
2. Il peut ensuite ajouter une série de questions/réponses (à chaque ajout la question est conservée en BDD et affichée au dessus du formulaire).
3. Il est nécessaire de "valider" le Qcm pour qu'il puisse être visible et réalisé par les élèves.
4. Il est également possible de ne pas le valider dans l'immédiat, et de revenir plus tard sur l'édition des questions.
5. Une fois validé, un qcm ne peut plus être édité.
6. Un Qcm peut être supprimé (il sera alors en réalité archivé), effectivement, il est nécessaire de conserver les données de celui ci en raison des passages déjà effectués (-> les élèves peuvent revoir les résultats  des qcms passés / détails des réponses données..).

7. Dans son espace, le formateur a accès à la liste des qcms créés, et peut à ce niveau, également effectuer les actions détaillées précédemment.