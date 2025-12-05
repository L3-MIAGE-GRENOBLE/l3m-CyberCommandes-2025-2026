Scénario PlanifierUneJournée-05
===============================

|                           |                                                                                             |
|---------------------------|---------------------------------------------------------------------------------------------|
| **En tant que** :         | Planificateur                                                                               |
| **Dans le contexte où** : | J'ai déjà affecté les parcours aux équipes de livraison.                                    |
| **Et où** :               | Deux arrêts maladie sont déclarés.                                                          |
| **Je veux** :             | Reconstituer les équipes.                                                                   |
| **Et** :                  | Réaffecter les livraisons en faisant un minimum de changements.                             |

J'essaie de reconstituer les équipes de sorte à induire le moins de changements possibles. 

- Je teste les recompositions possibles (toutes les façons de passer de 7 équipes à 6 équipes) pour voir ce que cela induit en terme de modification des parcours de livraisons quand on réaffecte aux équipes restantes les colis de l'équipe retirée. 

- Je teste une solution qui recalcule tout pour 6 équipes, indépendamment de la constitution des équipes. 

- Je compare les solutions avec la solution originale à 7 équipes. 