# Synthetic Benchmark of 80 Operational Anomalies for Microservices (Online Boutique)

## Description du Projet
Ce dépôt contient un jeu de données d'évaluation synthétique (Benchmark) de 80 scénarios d'incidents, spécialement conçu pour évaluer les capacités de diagnostic (Root Cause Analysis) des modèles d'Intelligence Artificielle (notamment les LLMs) dans les architectures microservices *cloud-native*.

##  Fiabilité et Légitimité des Sources
Bien que généré de manière procédurale pour les besoins d'évaluation, ce jeu de données est fondé sur des standards stricts de l'industrie et de la recherche académique :

1. **Architecture Cible Officielle** : Les données simulent l'architecture **Online Boutique** (anciennement *HipsterShop*), l'application de référence microservices open-source maintenue par Google Cloud.
2. **Taxonomie des Pannes (Fault Models)** : Les scénarios reproduisent fidèlement les comportements défaillants documentés dans le benchmark scientifique **RCAEval** et les données de l'**AIOps Challenge**.
3. **Structure Multi-source (Triplets)** : Les données respectent le triptyque de télémétrie standard (Métriques, Logs applicatifs, Traces OpenTelemetry), garantissant un réalisme total des corrélations causales.

##  Pourquoi une génération synthétique ? (Zero Data Leakage)
Dans le cadre de l'évaluation des Grands Modèles de Langage (LLMs), tester un modèle sur un sous-ensemble de ses données d'entraînement introduit un biais mathématique (Fuite de données / *Data Leakage*). 

Ce générateur a été créé pour produire un corpus de test **strictement inédit (Unseen Test Set)**. Il permet d'évaluer la véritable capacité de généralisation (*Zero-Shot Reasoning*) d'une IA face à une panne, plutôt que sa simple capacité de mémorisation.

## Structure du Dataset (Perfectly Balanced)
Pour éviter tout biais d'évaluation, le dataset est **parfaitement équilibré**. Il croise systématiquement les 10 microservices de l'application avec 8 catégories de pannes critiques, produisant exactement 10 cas par catégorie ($10 \times 8 = 80$ cas) :

* **Pannes Matérielles** : Saturation CPU (`cpu`), Fuite Mémoire (`mem`), Disque Plein (`disk`).
* **Pannes Réseau & Dépendances** : Latence Réseau (`delay`), Perte de Paquets (`loss`), Perte de connexion Base de données (`db_timeout`).
* **Erreurs Système** : Épuisement des Sockets (`socket`), Erreur de Configuration / CrashLoop (`config`).

Les horodatages (*timestamps*) et les identifiants de traces (*TraceIDs*) sont générés dynamiquement pour garantir des fenêtres temporelles uniques à chaque scénario.
##  Méthodologie de Génération du Triplet (Télémétrie Synthétique)
La validité scientifique de ce benchmark repose sur une génération procédurale stricte. Bien que synthétique, la télémétrie injectée n'est pas aléatoire : elle respecte les lois physiques et logiques des architectures microservices réelles.

Pour chaque scénario d'incident, le générateur produit un triplet cohérent de bout en bout :

* ** Métriques Numériques (Metrics) :** Les déviations statistiques sont indexées sur des seuils de criticité réels. Par exemple, une panne de type `Resource Exhaustion` n'injecte pas des nombres au hasard, mais force le `cpu_usage` à >99% tout en faisant mathématiquement chuter le `response_time`, respectant ainsi les lois de saturation matérielle.
* ** Journaux Applicatifs (Logs) :** Les gabarits (templates) de logs reproduisent à la lettre la syntaxe des erreurs standard des frameworks modernes. On y retrouve les exceptions canoniques de la JVM (`java.lang.OutOfMemoryError`), les alertes de l'OS Linux (`too many open files`), ou les rejets de l'orchestrateur Kubernetes (`CrashLoopBackOff`).
* ** Traces Distribuées (OpenTelemetry Traces) :** Les arbres d'appels simulent fidèlement la propagation des erreurs en cascade (Cascade Effect). Ils respectent la chaîne de dépendance (ex: un timeout sur le composant interne remonte jusqu'à l'`api-gateway`) et utilisent la nomenclature standard gRPC/HTTP (`DEADLINE_EXCEEDED`, `503 Bad Gateway`). L'injection de `TraceID` uniques (UUIDv4) et de latences aléatoires garantit la stochasticité temporelle indispensable pour tester un modèle d'IA.
