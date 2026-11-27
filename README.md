 Analyse du risque de crédit

# la Description du projet:

Ce projet analyse le risque de crédit à partir du jeu de données `german_credit_risk.csv`.
L'objectif est d'étudier les caractéristiques des clients classés comme bons ou mauvais payeurs,
puis d'identifier les variables associées au risque de défaut.

# les  Technologies utilisées:

- Python: langage utilisé pour l'analyse.
- Jupyter Notebook: environnement d'exécution.
- Pandas: manipulation et analyse des données.
- NumPy: opérations numériques et création de la variable cible.
- Matplotlib: création des graphiques

# Fichiers du projet:

- `Analyse_credit.ipynb` : notebook contenant le chargement, la préparation et l'analyse des données.
- `german_credit_risk.csv` : jeu de données utilisé par le notebook.

# Analyses réalisées:

# 1. Profil des mauvais payeurs
- Nombre de mauvais payeurs.
- Âge moyen.
- Montant moyen du crédit.
- Répartition selon la catégorie d'emploi.
- Histogramme de l'âge des mauvais payeurs.

# 2. Durée du crédit et risque:
- Comparaison de la durée moyenne du crédit entre bons et mauvais payeurs.
- Classement des crédits par catégories de durée : 1–12 mois, 13–24 mois, 25–36 mois et plus de 36 mois.
- Calcul et visualisation du taux de mauvais payeurs pour chaque catégorie.

# 3. Variables associées au risque:
Étude des écarts de taux de mauvais payeurs selon plusieurs variables :
- Âge
- Emploi
- Montant du crédit
- Durée
- Objet du crédit
- Logement
- Épargne
- Compte courant

Les catégories contenant moins de 20 clients sont exclues de cette comparaison.

# Installation:

Installez les bibliothèques nécessaires :

```bash
pip install pandas numpy matplotlib jupyter
```

## Exécution

1. Placez `Analyse_credit.ipynb` et `german_credit_risk.csv` dans le même dossier.
2. Ouvrez un terminal dans ce dossier.
3. Lancez Jupyter Notebook :

```bash
jupyter notebook
```

4. Ouvrez `Analyse_credit.ipynb` et exécutez les cellules dans l'ordre.

# Graphiques générés:

Le notebook enregistre les graphiques suivants :

- `age_mauvais_payeurs.png`
- `montant_credit.png`
- `taux_risque_duree.png`
- `variables_risque.png`

# Remarque:

Le fichier CSV doit porter exactement le nom `german_credit_risk.csv`, car c'est le nom utilisé
dans le code du notebook. Si votre fichier porte un autre nom, modifiez le nom dans la ligne
`pd.read_csv(...)` du notebook.