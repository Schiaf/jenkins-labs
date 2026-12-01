# TP A - Automatisation des tests unitaires avec JUnit et les test de performance avec Jmeter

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

# TP B - Intégration des tests de performance JMeter dans Jenkins

## Objectifs
- Découvrir les principes de base d'Apache JMeter.
- Créer et exécuter un scénario de test HTTP.
Utiliser Docker pour exécuter JMeter en mode non graphique.
Automatiser les tests de performance dans Jenkins.

## Préparation et exécution du scénario JMeter
À partir du dépôt GitHub Spring Petclinic, ouvrir un nouveau Codespace.
### 1. Créer le répertoire de travail :
```
mkdir -p performance
```
### 2. Créer le fichier performance/test.jmx

```

<?xml version="1.0" encoding="UTF-8"?>
<jmeterTestPlan version="1.2" properties="5.0" jmeter="5.6.3">
  <hashTree>
    <TestPlan guiclass="TestPlanGui" testclass="TestPlan" testname="Test Petclinic" enabled="true">
      <stringProp name="TestPlan.comments"></stringProp>
      <boolProp name="TestPlan.functional_mode">false</boolProp>
      <boolProp name="TestPlan.serialize_threadgroups">false</boolProp>
      <elementProp name="TestPlan.user_defined_variables" elementType="Arguments" guiclass="ArgumentsPanel" testclass="Arguments" testname="Variables" enabled="true">
        <collectionProp name="Arguments.arguments"/>
      </elementProp>
    </TestPlan>
    <hashTree>
      <ThreadGroup guiclass="ThreadGroupGui" testclass="ThreadGroup" testname="Utilisateurs" enabled="true">
        <stringProp name="ThreadGroup.num_threads">5</stringProp>
        <stringProp name="ThreadGroup.ramp_time">5</stringProp>
        <boolProp name="ThreadGroup.scheduler">false</boolProp>
        <stringProp name="ThreadGroup.duration"></stringProp>
        <stringProp name="ThreadGroup.delay"></stringProp>
        <elementProp name="ThreadGroup.main_controller" elementType="LoopController" guiclass="LoopControlPanel" testclass="LoopController" testname="Boucle" enabled="true">
          <boolProp name="LoopController.continue_forever">false</boolProp>
          <stringProp name="LoopController.loops">2</stringProp>
        </elementProp>
      </ThreadGroup>
      <hashTree>
        <HTTPSamplerProxy guiclass="HttpTestSampleGui" testclass="HTTPSamplerProxy" testname="Page accueil" enabled="true">
          <stringProp name="HTTPSampler.domain">example.com</stringProp>
          <stringProp name="HTTPSampler.port">443</stringProp>
          <stringProp name="HTTPSampler.protocol">https</stringProp>
          <stringProp name="HTTPSampler.path">/</stringProp>
          <stringProp name="HTTPSampler.method">GET</stringProp>
        </HTTPSamplerProxy>
        <hashTree/>
      </hashTree>
    </hashTree>
  </hashTree>
</jmeterTestPlan>
```
Ce scénario simule :

- 5 utilisateurs virtuels.

- Une montée en charge sur 5 secondes.

- 2 itérations par utilisateur.

- Une requête HTTP GET vers https://example.com.

### 3. Exécuter le scénario avec Docker :

```
docker run --rm \
  -v "$PWD:/work" \
  --entrypoint jmeter \
  dhanasekarsiva/jmeter:v5.6.3 \
  -n -t /work/performance/test.jmx \
  -l /work/performance/results.jtl
```
Explication des principales options :

--rm : Supprime le conteneur après exécution

-v : Monte le répertoire du projet dans le conteneur

--entrypoint jmeter : Lance explicitement l'exécutable JMeter

-n : Exécution en mode non graphique

-t : Indique le fichier de scénario

-l : Indique le fichier de résultats


### 4. Vérifier les résultats :

```
ls -lh performance/results.jtl
```

### 5. Versionner le scénario dans GitHub :

```
git add performance/test.jmx
git commit -m "Add JMeter performance test"
git push
```

## Automatisation avec Jenkins

À partir du scénario JMeter disponible dans GitHub, réaliser les travaux suivants :

- Créer un nouveau fichier Jenkinsfile.performance à la racine du dépôt.

- Définir un pipeline Jenkins permettant d'exécuter le scénario JMeter dans un conteneur Docker.

- Générer le fichier de résultats results.jtl.

- Archiver automatiquement les résultats dans Jenkins.

Créer un nouveau job Jenkins de type Pipeline, configuré pour récupérer le fichier Jenkinsfile.performance depuis GitHub.

Le job doit pouvoir être déclenché manuellement, indépendamment du pipeline Maven existant.

### Résultat attendu
Un nouveau pipeline Jenkins opérationnel permettant de lancer à la demande les tests JMeter et de consulter les résultats archivés dans les artefacts du build.
