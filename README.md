# Genetic Algorithm + MLP on Digits Dataset

Projet académique réalisé dans le cadre du cours d’analyse et conception d’algorithmes (UQTR).  
L’objectif est d’optimiser un modèle **MLPClassifier** grâce à un **algorithme génétique**, appliqué au dataset **Digits** (scikit-learn).

## 🧠 Objectif
- Tester différentes configurations de réseau de neurones (MLP)
- Optimiser automatiquement les hyperparamètres via un algorithme génétique
- Comparer les performances au fil des générations
- Visualiser l’évolution de la précision (fitness)

---

## 🔍 Fonctionnalités de l’algorithme génétique
- Population initiale aléatoire  
- Sélection des meilleurs individus  
- Reproduction (crossover)  
- Mutation contrôlée  
- Évaluation (`fitness`) avec la précision MLP  
- Graphique de performance moyenne par génération  

---

## 🛠️ Technologies utilisées
- Python  
- NumPy  
- scikit-learn (MLPClassifier, dataset Digits)  
- Matplotlib  

---

## ▶️ Exécution
1. Installer les dépendances :

```bash
pip install -r requirements.txt
