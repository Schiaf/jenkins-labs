# Intégration continue de la qualité du code avec Jenkins

## Contexte
À la suite du TP précédent, vous disposez d'une pipeline Jenkins permettant de construire l'application Java Spring Petclinic.
Vous allez maintenant faire évoluer cette pipeline afin d'y intégrer des contrôles automatisés de la qualité du code et de permettre le suivi de cette qualité dans le temps.

## Travail demandé

Faire évoluer le projet Spring Petclinic et sa chaîne d'intégration continue afin d'intégrer les outils suivants :
- Checkstyle : contrôler le respect des conventions de codage.
- PMD : détecter les mauvaises pratiques de programmation.
- CPD : détecter les duplications de code.
- SpotBugs : identifier les bugs potentiels dans le code.
Les analyses devront être exécutées automatiquement lors du build Jenkins.
Les résultats devront être publiés dans Jenkins afin de permettre :
- La consultation des rapports d'analyse.
- Le suivi du nombre d'anomalies détectées.
- La comparaison des résultats entre les différents builds.
- Le suivi de l'évolution de la qualité du code dans le temps.

## Résultat attendu
À l'issue de ce TP, la pipeline Jenkins devra permettre non seulement de construire l'application 
Spring Petclinic, mais également de contrôler automatiquement la qualité du code et d'en suivre 
l'évolution d'un build à l'autre.
