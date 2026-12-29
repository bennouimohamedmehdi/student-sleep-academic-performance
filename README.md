# Prédire une mauvaise performance scolaire à partir du sommeil et du mode de vie

Projet de classification en Python (pandas, scikit-learn) sur une enquête déclarative auprès d'étudiants.

## Question

Peut-on prédire si un étudiant déclare une performance scolaire « Poor » à partir de ses habitudes de sommeil, de son stress et de son mode de vie ?

## Données

- **Source :** *Student Insomnia and Educational Outcomes Dataset*, Mendeley Data, version 2, DOI 10.17632/5mvrx4v62z.2. Auteur indiqué sur la page de la version 2 : Akik Abdullah.
- **Licence :** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Le fichier CSV est inclus dans le dossier `data/`, sans modification. Tout le nettoyage est fait dans le notebook.
- **Contenu :** 996 réponses, 16 colonnes, aucune valeur manquante, aucun doublon complet. Réponses horodatées du 24 octobre au 15 décembre 2024.
- **Échantillon :** surtout des étudiants de 3ᵉ année (419) et de master (481). Les étudiants de 1ʳᵉ et 2ᵉ année (22 et 74) sont regroupés.

## Méthode

1. Renommage des colonnes, contrôle de la qualité des données.
2. Encodage ordinal des réponses (l'ordre des catégories est conservé).
3. Cible binaire : performance « Poor » (491 étudiants) contre les autres (505).
4. Séparation 80 % entraînement / 20 % test, avec la même proportion de classes.
5. Comparaison de 3 modèles contre un modèle de base (classe majoritaire), en validation croisée à 5 plis.
6. Matrice de confusion et importance par permutation du meilleur modèle.
7. Version B : ajout des variables « conséquences » (concentration, fatigue, absences, devoirs) pour vérifier leur effet.

## Résultats (validation croisée à 5 plis sur 796 étudiants)

| Modèle | Accuracy | F1 | AUC |
|---|---|---|---|
| Base (classe majoritaire) | 0,508 | 0,000 | 0,500 |
| Régression logistique | 0,577 | 0,582 | 0,639 |
| **Forêt aléatoire** | **0,614** | **0,604** | **0,653** |
| Gradient boosting | 0,595 | 0,586 | 0,647 |

Sur le jeu de test (200 étudiants), la forêt aléatoire obtient 0,595 d'accuracy, 0,576 de F1 et 0,651 d'AUC. Ajouter les variables « conséquences » ne change presque rien (forêt aléatoire : accuracy 0,615, AUC 0,660).

**Conclusion :** le gain par rapport au modèle de base est réel mais modeste : les habitudes de sommeil et de mode de vie déclarées prédisent peu la performance scolaire déclarée. Aucune variable ne ressort nettement de l'importance par permutation.

## Limites

- Données déclaratives issues d'un questionnaire volontaire : biais de réponse possible (toutes les corrélations avec la cible sont positives, y compris pour l'activité physique).
- Incohérence entre la durée de sommeil et la difficulté à s'endormir : 93 à 95 % de ceux qui déclarent dormir plus de 7 heures disent avoir souvent ou chaque nuit du mal à s'endormir. La durée de sommeil déclarée est peu fiable.
- Échantillon déséquilibré selon l'année d'études.
- La cible « Poor » contre le reste est un choix de découpage ; les performances « Good » et « Excellent » sont trop rares (41 étudiants).
- Jeu de test de 200 étudiants : les scores de test varient de plusieurs points d'un découpage à l'autre. Aucune conclusion causale.

## Lancer le projet

```
pip install -r requirements.txt
jupyter notebook projet.ipynb
```

## Citation des données

Student Insomnia and Educational Outcomes Dataset, Mendeley Data, version 2, DOI 10.17632/5mvrx4v62z.2. Licence CC BY 4.0. Les données n'ont pas été modifiées.
