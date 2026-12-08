# Recherche d'information dans la littérature scientifique

Projet du MOD 7.2 (Introduction à la science des données), École Centrale de Lyon, BE séances 4, 5 et 6.

On construit un moteur de recherche d'articles scientifiques. Pour une requête (un article), on dispose d'environ 30 candidats : 5 articles qu'elle cite (positifs) et 25 articles tirés au hasard (négatifs). Le moteur donne un score à chaque candidat pour faire remonter les articles cités.

## Contenu du dépôt

- `BE_CS2.ipynb` : le notebook avec tout le code.
- `requirements.txt` : les bibliothèques Python nécessaires.

Les données ne sont pas dans le dépôt.

## Installation

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Données

Télécharger les fichiers de la compétition Kaggle et les placer dans un dossier `dataset_BE2/` à la racine du projet :

```
dataset_BE2/
├── corpus.jsonl
├── queries.jsonl
├── valid.tsv
├── test_final.tsv
└── sample_submission.csv
```

## Exécution

Ouvrir `BE_CS2.ipynb` avec Jupyter et exécuter les cellules **dans l'ordre**, de haut en bas.

- La première exécution de la partie 4 calcule les embeddings de tout le corpus (plusieurs minutes sans GPU). Ils sont sauvegardés dans `dataset_BE2/embeddings.pkl`, puis rechargés aux exécutions suivantes.
- La dernière partie écrit le fichier de soumission Kaggle `dataset_BE2/submission.csv`.

## Organisation du notebook

1. Chargement des données
2. Exploration et matrice Documents × Termes (`CountVectorizer`)
3. Similarité cosinus, moteur de recherche « creux », variantes (mots-outils, TF-IDF, titre + résumé)
4. Embeddings avec `sentence-transformers` (`all-MiniLM-L6-v2`)
5. Moteur de recherche dense et évaluation (précision, rappel, F-mesure, AUC)
6. Modèle thématique (LDA)
7. Graphe de citations (NetworkX) : indicateurs et centralités
8. Représentations enrichies par les voisins du graphe, test de plusieurs valeurs de α et comparaison des 3 approches
11. Soumission Kaggle

## Résultats sur `valid.tsv`

| Approche | Précision (top 5) | Rappel (top 5) | F-mesure | AUC |
|---|---|---|---|---|
| Creuse (TF-IDF titre + résumé) | 0,613 | 0,622 | 0,617 | 0,805 |
| Dense (`all-MiniLM-L6-v2`) | 0,803 | 0,815 | 0,808 | 0,956 |
| Dense + graphe (α = 0,5) | 0,837 | 0,849 | 0,842 | 0,970 |
