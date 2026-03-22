# Optimisation d’allocation de ressources (Projet Paris Duchesse)

## Description

Ce projet traite un problème d’allocation dynamique de ressources sous contraintes dans le cadre d’un scénario de rénovation de bureaux.

L’objectif est de minimiser le nombre total de déménagements nécessaires pour passer d’une configuration initiale à une configuration finale, tout en respectant des contraintes de capacité, de rénovation par phases, et de séparation entre certains services.

## Approche

Le projet repose sur plusieurs formulations d’optimisation :

- programmation linéaire relaxée (LP)
- programmation linéaire en nombres entiers (MILP)
- problème pénalisé avec norme L1
- relaxation semi-définie positive (SDP)
- heuristique de réparation guidée par les scores de la relaxation SDP

## Résultats principaux

- borne théorique obtenue par relaxation linéaire : **30 mouvements**
- solution entière finale obtenue : **36 mouvements**
- écart résiduel d’environ **5 %** par rapport à la borne corrigée
- taux de succès de l’heuristique de réparation : **100 %** sur 10 000 essais

## Outils

- Python
- CVXPY
- Jupyter Notebook

## Contenu du dépôt

- `Code_notebook.ipynb` : implémentation des modèles et expérimentations
- `Rapport.pdf` : rapport détaillé avec modélisation, analyse et résultats
- `Enonce_MDS.pdf` : énoncé du projet
- `README.md` : présentation synthétique du projet

## Contexte

Projet académique réalisé en binôme dans le cadre du Master 1 Informatique, Décision, Données, pour l’UE *Mathematics for Data Science*.

