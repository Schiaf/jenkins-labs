# Automatisation des tests unitaires avec JUnit et Jenkins

## Contexte
À la suite des TP précédents, vous disposez d'une pipeline Jenkins permettant de construire l'application Spring Petclinic et d'effectuer des analyses automatisées de la qualité du code.
Vous allez maintenant faire évoluer le projet afin d'intégrer l'exécution automatisée des tests unitaires et le suivi de leurs résultats dans Jenkins.

## Travail demandé

Faire évoluer le projet Spring Petclinic afin de :
- Mettre en place des tests unitaires avec JUnit.
- Vérifier le bon fonctionnement des principales fonctionnalités de l'application à travers les tests.
- Intégrer l'exécution automatique des tests dans la pipeline Jenkins.
- Générer et publier les rapports de tests dans Jenkins.
- Consulter les résultats des tests : tests réussis, échoués et ignorés.
- Assurer le suivi de l'évolution des résultats des tests d'un build à l'autre.

## Résultat attendu
À l'issue de ce TP, la pipeline Jenkins devra permettre de construire l'application, d'exécuter 
automatiquement les tests unitaires et de suivre leurs résultats dans le temps afin de détecter 
rapidement toute régression fonctionnelle.
