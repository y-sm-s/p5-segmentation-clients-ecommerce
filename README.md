# Segmentation clients d'un site e-commerce

Projet 5 — Formation Data Scientist, OpenClassrooms

---

## Contexte métier

Olist est une marketplace brésilienne qui met en relation des vendeurs indépendants et des acheteurs. L'équipe marketing souhaite mieux cibler ses campagnes en regroupant les clients selon leurs comportements d'achat.

L'objectif est de produire une segmentation actionnable et maintenable dans le temps, accompagnée d'un contrat de maintenance précisant la fréquence de réentraînement recommandée.

---

## Données

Source : [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Le jeu de données n'est pas inclus dans ce dépôt. Téléchargez les fichiers CSV depuis Kaggle et placez-les à la racine du projet avant d'exécuter le notebook.

Le dataset contient 100 000 commandes passées entre 2016 et 2018 : commandes, paiements, clients, produits, vendeurs et avis.

---

## Méthodologie

1. **Exploration des données** : analyse de 8 tables (commandes, paiements, clients, produits, avis), identification des relations et jointures
2. **Feature engineering RFM** : construction des variables Récence, Fréquence et Montant par client
3. **Clustering** : sélection du nombre optimal de clusters (méthode du coude, silhouette score), entraînement K-Means
4. **Interprétation des segments** : profilage de chaque cluster selon les dimensions RFM
5. **Contrat de maintenance** : évaluation de la stabilité temporelle du modèle via l'Adjusted Rand Index (ARI) sur 26 semaines glissantes

---

## Résultats

4 segments identifiés :

| Cluster | Taille | Profil |
|---|---|---|
| 1 | 54% (50 530 clients) | Clients récents, peu fidèles |
| 3 | 40% (37 319 clients) | Clients anciens, achat unique |
| 2 | 3% (2 796 clients) | Anciens fidèles, fréquence élevée |
| 0 | 3% (2 699 clients) | Gros acheteurs ponctuels, forte valeur |

**Stabilité temporelle** : l'ARI reste >= 0,7 sur la période analysée, ce qui valide la robustesse du modèle et justifie un réentraînement trimestriel plutôt que mensuel.

---

## Stack technique

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn (K-Means, silhouette)
- yellowbrick (visualisation clustering)
- scipy

---

## Structure du projet

```
p5-segmentation-clients-ecommerce/
├── notebooks/
│   └── 01_segmentation_clients_rfm.ipynb   # EDA, RFM, K-Means, contrat de maintenance
├── reports/
│   └── presentation.pdf                     # Présentation de soutenance
├── requirements.txt
└── README.md
```

---

## Installation

```bash
git clone https://github.com/<votre-username>/p5-segmentation-clients-ecommerce.git
cd p5-segmentation-clients-ecommerce
pip install -r requirements.txt
```

Téléchargez les fichiers CSV Olist depuis Kaggle, placez-les à la racine du projet, puis ouvrez le notebook :

```bash
jupyter notebook notebooks/01_segmentation_clients_rfm.ipynb
```
