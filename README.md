# Prédiction du Groupe Sanguin à partir des Empreintes Digitales

## 1. Contexte et Motivation
La détermination du groupe sanguin est une étape cruciale en médecine, notamment pour les transfusions, les greffes et la gestion des urgences.  
Les méthodes traditionnelles (tests sérologiques) sont souvent **coûteuses** et **longues**.  

Ce projet propose une approche innovante utilisant **l’apprentissage automatique** pour prédire le groupe sanguin à partir des empreintes digitales.  
Cette méthode présente plusieurs avantages :
- **Non invasive**
- **Rapide**
- **Économique**

Les empreintes digitales, uniques et riches en caractéristiques (minuties, boucles, arches), offrent une base fiable pour la classification.

---

## 2. Description du Dataset
Le dataset utilisé provient de **Kaggle** et est intitulé :  
👉 [Finger Print based Blood Group Dataset](https://www.kaggle.com/datasets/rajumavinmar/finger-print-based-blood-group-dataset)

### Caractéristiques principales :
- **Images d’empreintes digitales** : chaque enregistrement contient une image de haute qualité.
- **Groupes sanguins associés** : chaque image est étiquetée avec son groupe sanguin (ABO : A, B, AB, O et Rhésus : + ou -).
- **Caractéristiques extraites** : les minuties, boucles, arches et autres motifs de texture sont dérivés à l’aide de techniques de traitement d’images.
- **Taille du dataset** : plus de 500 images par groupe sanguin.

---

## 3. Objectifs du Projet
- Développer un modèle de machine learning capable de **prédire le groupe sanguin** à partir d’une empreinte digitale.  
- Comparer différentes approches de classification afin d’identifier la plus performante.

---

## 4. Méthodologie

### a. Prétraitement des images
- Conversion des empreintes en format exploitable par les algorithmes.
- Normalisation et redimensionnement pour assurer la cohérence.

### b. Extraction des caractéristiques
- Application de techniques de traitement d’image pour extraire :
  - Minuties  
  - Boucles  
  - Arches  
  - Motifs de texture  

### c. Entraînement des modèles
Plusieurs algorithmes de classification seront testés :
- **K-Nearest Neighbors (KNN)** : classification basée sur la proximité des échantillons.  
- **Support Vector Machine (SVM)** : séparation optimale des classes par hyperplan.  
- **Random Forest (RF)** : ensemble d’arbres de décision pour améliorer la précision.  
- **Decision Tree (DT)** : modèle arborescent basé sur des règles de décision.

### d. Évaluation
Les performances seront mesurées à l’aide de :
- **Précision**
- **Rappel**
- **F1-score**

---

## 5. Résultats attendus
- Démontrer la faisabilité de la prédiction du groupe sanguin à partir d’empreintes digitales.  
- Identifier le modèle le plus performant parmi ceux testés.  
- Fournir une solution **rapide, fiable et économique** applicable en contexte médical.
