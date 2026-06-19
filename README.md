# 🔬 Synthetic Benchmark of 80 Operational Anomalies for Microservices (Online Boutique)

![Version](https://img.shields.io/badge/version-1.0-blue.svg)
![Research](https://img.shields.io/badge/Research-Loria_RESIST-darkred.svg)
![Task](https://img.shields.io/badge/Task-Root_Cause_Analysis_(RCA)-success.svg)
![Format](https://img.shields.io/badge/Format-JSON--ChatML-yellow.svg)

## 📖 Description du Projet

Ce dépôt contient un jeu de données d'évaluation synthétique (Benchmark) composé de **80 scénarios d'incidents**. Il a été spécialement conçu pour évaluer les capacités de diagnostic (*Root Cause Analysis - RCA*) des modèles d'Intelligence Artificielle (notamment les Grands Modèles de Langage - LLMs) dans les architectures microservices *cloud-native*.

Contrairement aux jeux de données massifs d'entraînement, ce benchmark sert d'**ensemble de test de référence (Test Set)** pour mesurer la capacité de généralisation d'un modèle face à une télémétrie hétérogène (Métriques, Logs, Traces).

---

## 🎯 Pourquoi une génération synthétique ? (Zero Data Leakage)

Dans le cadre de l'évaluation scientifique des LLMs (ex: Llama 3.2), tester un modèle sur un sous-ensemble de ses propres données d'entraînement introduit un biais mathématique majeur appelé **Fuite de données (*Data Leakage*)**. 

Ce générateur a été créé spécifiquement pour produire un corpus de test **strictement inédit (*Unseen Test Set*)**. Il permet d'évaluer la véritable capacité de raisonnement (*Zero-Shot Reasoning*) d'une IA face à une panne complexe, garantissant qu'elle a compris la sémantique de l'incident, et non qu'elle a simplement mémorisé une ligne de log vue lors de son fine-tuning.

---

## 🏗️ Fiabilité et Légitimité des Sources

Bien que généré de manière procédurale pour les besoins stricts de l'évaluation, ce jeu de données n'est pas "aléatoire". Il est fondé sur les standards de l'industrie et de la recherche académique :

1. **Architecture Cible Officielle** : Les données simulent l'architecture **Online Boutique** (anciennement *HipsterShop*), l'application de référence microservices open-source maintenue par Google Cloud.
2. **Taxonomie des Pannes (Fault Models)** : Les scénarios reproduisent fidèlement les comportements défaillants documentés dans le benchmark scientifique de référence **RCAEval** et les cas historiques de l'**AIOps Challenge**.
3. **Structure Multi-source (Triplets)** : Chaque observation respecte le triptyque de télémétrie standard (Métriques, Logs applicatifs, Traces OpenTelemetry), garantissant un réalisme total des corrélations causales.

---

## 💻 Architecture du Générateur & Logique Algorithmique (Code Internals)

Pour expliciter la manière dont le script Python orchestre la création de ce benchmark, la génération repose sur un couplage entre des **modèles statistiques stochastiques (fonctions aléatoires)** et des **gabarits structurels (templates déterminés)**.

### 1. Modélisation et Injection des Métriques (Bruit et Spikes)
Les métriques numériques de performance ne sont pas fixes d'un cas à un autre. Le script simule un comportement d'infrastructure dynamique :
* **Bruit de fond (Background Noise)** : Pour éviter des lignes plates artificielles, le script génère un bruit gaussien autour de la ligne de base du service à l'aide de `numpy.random.normal(loc, scale)`.
* **Fonctions de saturation (Spike Injection)** : Lorsqu'une panne est déclenchée sur un service (ex: `cpu` sur `paymentservice`), une fonction mathématique force le métrique cible à transiter vers un état critique (ex: `cpu_usage` > 95%). 
* **Corrélations physiques indirectes** : Le code lie logiquement les variables entre elles. Par exemple, si une perte de paquets réseau (`packet_drop_rate`) est instanciée, le script applique un coefficient multiplicateur aléatoire sur le temps de traitement (`response_time_ms`) pour simuler les retransmissions TCP induites.

### 2. Gabarits Applicatifs Déterministes (Log Templates)
Afin de coller à la réalité des architectures de production, le générateur utilise un dictionnaire de correspondances (Mapping) contenant les signatures d'erreurs réelles des frameworks (Java, Go, Python, C#) utilisés dans *Online Boutique* :
* **Pannes matérielles** : Injection de gabarits système canoniques comme `java.lang.OutOfMemoryError: Java heap space` ou `OS Error: too many open files`.
* **Pannes d'orchestration (Kubernetes)** : Utilisation de messages d'événements officiels du plan de contrôle comme `Back-off restarting failed container` ou `CrashLoopBackOff`.
* Les variables dynamiques (comme l'ID du conteneur ou le timestamp exact) sont interpolées dynamiquement dans ces chaînes de caractères au moment de l'écriture du JSON.

### 3. Génération Procédurale des Traces (Cascade Effect)
Les arbres d'appels distribués (OpenTelemetry/Jaeger) respectent strictement la topologie réseau de l'application. Le script Python contient la matrice d'adjacence (le graphe orienté) de l'`Online Boutique`.
* **Stochasticité des IDs** : Chaque transaction de trace se voit attribuer un identifiant unique universel via la fonction `uuid.uuid4().hex[:8]`, simulant un `TraceID` OpenTelemetry standard sur 32 bits hexadécimaux.
* **Propagation de l'erreur (Cascade Effect)** : Si le code injecte un problème sur un microservice interne (ex: `cartservice`), l'algorithme parcourt le graphe à l'envers jusqu'à la racine (`api-gateway`). Il génère ainsi une chaîne de spans cohérente où la latence globale calculée est la somme des latences des services enfants augmentée d'un délai réseau aléatoire (`random.uniform(min, max)`).

---

## ⚖️ Structure du Dataset (Perfectly Balanced)

Pour éviter tout biais de classification lors de l'évaluation du F1-Score, le dataset est **parfaitement équilibré**. Il croise systématiquement les 10 microservices de l'application avec 8 catégories de pannes critiques, produisant exactement 10 cas par catégorie ($10 \times 8 = 80$ cas uniques) :

* 💻 **Pannes Matérielles** : Saturation CPU (`cpu`), Fuite Mémoire (`mem`), Disque Plein (`disk`).
* 🌐 **Pannes Réseau & Dépendances** : Latence Réseau (`delay`), Perte de Paquets (`loss`), Perte de connexion Base de données (`db_timeout`).
* 🛠️ **Erreurs Système** : Épuisement des Sockets (`socket`), Erreur de Configuration / CrashLoop (`config`).

---

## 🔍 Aperçu des Données (Exemples JSON)

Les données sont formatées de manière à être directement intégrables dans des prompts LLM (format ChatML). Chaque entrée contient l'état courant du système (le `input`) et la vérité terrain attendue (la `reponse_attendue`).

