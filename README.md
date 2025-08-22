# Analyse de logs Web

## Description
Projet pour l'analyse de logs web en utilisant Python et Pandas.
Le script extrait :
- Les pages les plus visitées
- Les erreurs fréquentes (codes 4xx et 5xx)
- Le trafic par heure

## Structure
- `data/` : Contient le fichier de logs `big_logs.txt`.
- `output/` : Contient les CSV générés après analyse.
- `src/` : Contient le script Python `analyse_logs_pandas.py`.
- `requirements.txt` : Packages nécessaires pour exécuter le projet.

## Installation
```bash
git clone <ton-repo-github>
cd analyse_logs_project
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
