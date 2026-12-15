# Nettoyage des transactions retail — Power BI

## Objectif

Nettoyer les transactions fictives de janvier à mai 2026, documenter les
problèmes de qualité et présenter les ventes et la rentabilité dans Power BI.
Le fichier source reste inchangé.

## Livrables

- `retail-sales-raw.csv` : données source d'origine
- `data-dictionary.xlsx` : dictionnaire des champs fourni
- `retail-sales-clean.csv` : export des 483 transactions propres
- `quality-log.csv` : journal consolidé des anomalies et actions
- `validation-template.csv` : trois tests avec résultats observés et preuves
- `retail-sales-analysis.pbix` : rapport final à enregistrer après actualisation
- `retail-sales-analysis.pbit` : modèle de départ, facultatif si le PBIX final est fourni

Le dossier `old` contient des fichiers de travail historiques archivés. Ils ne
font pas partie du workflow ni des livrables Power BI.

## Ouvrir et actualiser le rapport

1. Ouvrir `retail-sales-analysis.pbit` avec Power BI Desktop.
2. Si Power BI le demande, vérifier le chemin de `retail-sales-raw.csv`.
3. Actualiser les données et vérifier les tables du rapport.
4. Enregistrer le rapport actualisé sous `retail-sales-analysis.pbix`.

Le fichier `.pbit` est un modèle; le `.pbix` actualisé est le livrable final
interactif.

## Fichiers CSV de sortie

`retail-sales-clean.csv` est l'export ligne par ligne de `Transactions_propres`.
Il contient 483 lignes de données, des dates au format `YYYY-MM-DD` et les
colonnes `sales_amount`, `net_amount` et `profit_amount`.

`quality-log.csv` contient une ligne par anomalie relevée : doublon exact,
date invalide ou prix unitaire manquant. Les lignes du journal peuvent
correspondre à des catégories qui se chevauchent; ne pas additionner les
comptes pour en déduire le nombre de transactions rejetées. Le journal est un
fichier de contrôle séparé et n'est pas une requête chargée dans le PBIX.

## Règles de nettoyage

- Conserver la source brute et travailler dans Power Query.
- Traiter comme doublons uniquement les lignes identiques sur toutes les
  colonnes; garder une occurrence. Des commandes différentes à la même date
  restent distinctes.
- Convertir les dates strictement au format `YYYY-MM-DD`. Les dates invalides
  apparaissent dans la requête `Dates_rejetees`.
- Mettre à part les lignes avec un prix manquant dans `prix_manquant`; ne pas
  inventer de prix.
- Nettoyer les espaces et uniformiser la casse de `category`.
- Garder dans `Transactions_propres` les lignes valides et dédoublonnées.
- Calculer `sales_amount = quantity * unit_price`.
- Calculer `net_amount` à zéro pour les commandes retournées; sinon, il égale
  `sales_amount`.
- Calculer `profit_amount` pour les commandes non retournées avec
  `quantity * (unit_price - unit_cost)`; les retours ont un profit de zéro.

## Résultats et validation

La table propre contient 483 transactions. Les requêtes de contrôle peuvent
être construites à des étapes différentes du dédoublonnage; leurs nombres de
lignes ne doivent donc pas être additionnés comme s'il s'agissait de groupes
exclusifs.

`validation-template.csv` vérifie dans Power BI :

- Une transaction normale non retournée (`ORD-0015`)
- Un prix manquant (`ORD-0149`)
- Une date invalide (`ORD-0018`)

Les preuves désignent les requêtes Power BI `Transactions_propres`,
`prix_manquant` et `Dates_rejetees`. Un test est réussi si le résultat observé
correspond à l'attendu et que la ligne est vérifiable dans la requête citée.
