# Analyse de sentiments : texte et X (Twitter)

Application web Flask qui classe un texte en anglais, ou les derniers posts d'un compte X, en **positif** ou **négatif**. Projet de fin d'études.

![Aperçu de l'application](docs/apercu.png)

## Fonctionnalités

- Analyse d'un texte libre
- Analyse des posts récents d'un compte X (hors reposts et réponses)
- Résumé avec pourcentages et graphique circulaire
- Modes clair et sombre

## Modèle et résultat

| | |
|---|---|
| Données | [Sentiment140](http://help.sentiment140.com/for-students), échantillon équilibré de 200 000 tweets |
| Vectorisation | TF-IDF, 5 000 termes |
| Classifieur | Régression logistique |
| Découpage | 80 % entraînement, 20 % test |
| **Exactitude sur le test** | **75,7 %** |

Le détail est dans [`train_model.ipynb`](train_model.ipynb).

### Limites

- Le modèle est entraîné sur des tweets en anglais : les résultats en français ou en arabe ne sont pas fiables.
- Deux classes seulement, sans catégorie neutre.
- L'ironie et le contexte ne sont pas pris en compte.

## Installation

```bash
git clone https://github.com/SALAH0312/NLP_Sentiments_Analysis_Project.git
cd NLP_Sentiments_Analysis_Project
python -m venv venv
source venv/bin/activate        # Windows : .\venv\Scripts\activate
pip install -r requirements.txt
python application_finale.py
```

Puis ouvrir http://127.0.0.1:5000.

### Activer l'analyse d'un compte X (optionnel)

L'analyse de texte fonctionne sans clé. Pour analyser un compte, définir un Bearer Token de l'API X avant de lancer l'application :

```bash
export X_BEARER_TOKEN="..."     # PowerShell : $env:X_BEARER_TOKEN="..."
```

Ne jamais écrire ce token dans le code.

### Réentraîner le modèle

Télécharger Sentiment140, le placer à la racine sous le nom `twitter.csv`, installer `pandas` et `jupyter`, puis exécuter `train_model.ipynb`.

## Structure

```
application_finale.py   application Flask (interface et API)
sentiment_model.pkl     modèle entraîné
train_model.ipynb       préparation, entraînement et évaluation
requirements.txt        dépendances
```

## Auteur

[Salah Khalis](https://github.com/SALAH0312), data scientist et développeur full-stack. [Portfolio](https://portfolio-vert-psi-fj848na472.vercel.app)
