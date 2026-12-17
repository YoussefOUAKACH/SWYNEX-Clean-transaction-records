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

- `screenshots/` : captures Power BI des trois tests de validation

> **Données synthétiques.** `retail-sales-raw.csv` est un jeu de données fictif
> fourni par SWYNEX pour un cas d'entraînement. Il ne contient aucune donnée
> réelle de client ni d'entreprise.

## Outils et environnement

- Power BI Desktop (version utilisée : à compléter), Power Query (langage M)
- Aucune autre source que `retail-sales-raw.csv`; aucune donnée synthétique
  supplémentaire n'a été créée
- Les fichiers CSV de sortie sont encodés en UTF-8

## Workflow : de la source aux livrables

1. `retail-sales-raw.csv` est importé dans Power Query sans être modifié.
2. Les doublons exacts sont supprimés (une occurrence conservée).
3. Les dates sont converties au format `YYYY-MM-DD`; les échecs vont dans
   `Dates_rejetees`.
4. Les lignes sans prix unitaire vont dans `prix_manquant`.
5. `category` est nettoyée (espaces, casse) et les montants sont calculés.
6. `Transactions_propres` est exportée vers `retail-sales-clean.csv`.
7. Les anomalies sont consolidées dans `quality-log.csv`, et les trois tests
   sont consignés dans `validation-template.csv`.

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

## Inspection des identifiants de commande

Les doublons ont été inspectés sur `order_id` comme sur la ligne entière.
Les 25 doublons détectés sont tous des doublons exacts (les 8 colonnes sont
identiques). Après leur suppression, aucun `order_id` n'apparaît plus d'une
fois : il n'existe donc pas de commande avec le même identifiant mais un
contenu différent.

## Rapprochement des comptes

| Étape | Lignes |
|---|---|
| Source brute | 525 |
| Doublons exacts supprimés | −25 |
| Après dédoublonnage | 500 |
| Dates invalides (après dédoublonnage) | 10 |
| Prix unitaires manquants (après dédoublonnage) | 8 |
| Ligne présentant les deux problèmes | 1 |
| Lignes mises à l'écart (10 + 8 − 1) | −17 |
| **Transactions propres** | **483** |

La source brute contient 12 dates invalides et 10 prix manquants : 2 de
chaque se trouvent sur des lignes en double, déjà retirées au dédoublonnage.
Le journal qualité ne les compte donc pas une seconde fois.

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
`prix_manquant` et `Dates_rejetees`, les lignes correspondantes de
`retail-sales-clean.csv` et `quality-log.csv`, et une capture d'écran par test
dans `screenshots/`. Un test est réussi si le résultat observé
correspond à l'attendu et que la ligne est vérifiable dans la requête citée.

## Hypothèses

- Un doublon est une ligne identique sur les 8 colonnes; deux commandes
  différentes à la même date restent distinctes.
- Une date est valide uniquement si elle respecte `YYYY-MM-DD` et correspond
  à un jour réel du calendrier.
- Un prix manquant n'est jamais estimé : la ligne est mise à l'écart.
- `returned = 1` signifie que la commande est retournée; son montant net et
  son profit valent zéro.

## Limites

- Une seule source, couvrant janvier à mai 2026; les résultats ne sont pas
  généralisables à d'autres données.
- Les lignes mises à l'écart (dates invalides, prix manquants) ne sont pas
  corrigées : elles nécessiteraient une source fiable pour être récupérées.
- Les montants agrégés excluent ces 17 lignes et sont donc légèrement
  sous-estimés par rapport à l'activité réelle.
- Les tests de validation ont été vérifiés manuellement dans Power BI; ils ne
  sont pas automatisés.
