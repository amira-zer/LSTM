# LSTM
Système de détection d’intrusion basé sur LSTM pour classifier le trafic réseau (normal vs attaque). Entraîné sur NSL-KDD avec prétraitement, modélisation et évaluation. Une interface interactive  permet de tester le modèle en temps réel.
# 🔐 Système de Détection d’Intrusion avec LSTM

## 📌 Description

Ce projet consiste à développer un modèle LSTM pour détecter les intrusions réseau en classifiant le trafic en normal ou attaque, dans le cadre de la cybersécurité.

## 📂 Contenu du projet

* 📓 `TP_LSTM.ipynb` : Notebook contenant le code (prétraitement, entraînement, test)
* 📄 `rapport.pdf` : Rapport détaillé du TP
* 🌐 `index.html` : Interface web pour tester le modèle

## 📊 Dataset

Utilisation du dataset NSL-KDD (41 features + 1 label).

## ⚙️ Technologies utilisées

* Python (TensorFlow / Keras)
* Pandas, NumPy, Scikit-learn
* HTML / CSS (interface)

## 🚀 Exécution

### ▶️ Notebook

Ouvrir le fichier `.ipynb` avec Jupyter Notebook ou Jupyter Lab.

### ▶️ Interface

Ouvrir le fichier `index.html` dans un navigateur.

## 📈 Résultats

Le modèle atteint une bonne précision dans la détection des intrusions réseau.

## 🔐 Applications

* Détection d’attaques DDoS
* Activités de botnet
* Accès non autorisés

## 📌 Conclusion

Le modèle LSTM permet d’analyser efficacement les séquences de trafic réseau et d’identifier les comportements malveillants.
