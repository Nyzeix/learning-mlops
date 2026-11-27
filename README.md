# learning-mlops
Cours - Apprentissage du MLOps

# 04 - 02 - 2.1

| Éléments | catégorie |
| --- | --- |
| Mois utilisé pour l'entrainement | Entrée (trafic variable durant l'année) |
| Valeur de RMSE | Sortie, valeur indicative de l'erreur de prédiction |
| Modèle enregistré dans un fichier | Sortie, modèle fonctionnel obtenu |
| Valeur d'un hyperparamètre | Entrée et paramètre d'un modèle, influe ses résultats |
| Version du code exécuté | Valeur indicative |

# 04 - 02 - 2.2
## Scénario 1 (expérience locale)

### Correction au lancement de MLFlow
Pour prendre la même db que celle noté dans le jupyter:
```bash
mlflow ui --backend-store-uri sqlite:////workspaces/learning-mlops/notebooks/mlflow.db --host 0.0.0.0 --port 5000
```

![alt text](captures/2026-11-27_15-16-17.png)

## Scénario 2 (Serveur local et SQLite)

Pour lancer MLFlows:
```bash
mlflow server \
  --host 0.0.0.0 \
  --port 5000 \
  --backend-store-uri  sqlite:////workspaces/learning-mlops/notebooks/mlflow.db \
  --serve-artifacts \
  --artifacts-destination ./mlartifacts
```

## 11. Vérification

1. Les données sont conservées dans les bases de données SQL de MLFlows.
2. Le scénario 1 ne nécessite pas de serveur car les données sont sauvegardées en local.
3. Au scénario 2, les données sont enregistrés dans la base de données d'un serveur local. La manière de fonctionner pour un serveur distant ne doit pas être bien différente.
4. Je cite le document: "Le code de suivi ne dépend pas du lieu de stockage. La configuration placée avant l'exécution détermine où MLflow envoie les paramètres, les métriques et les artefacts."
5. Parce que nous ne disposons pas de serveur distant.



# 04 - 02 - 2.3

## 11 Vérifier la traçabilité

3, 4
Description et version
![alt text](captures/2026-11-27_16-36-45.png)

1, 2
Lien vers l'exécution source, RMSE.
![La RMSE de validation de cette exécution ](captures/2026-11-27_16-38-11.png)

5. Alias champion
![Alias champion sur la V2 (lancé plusiurs fois de mon côté)](captures/2026-11-27_16-40-54.png)

## Exercice 12
L'ensemble de l'exercice 12 est dans le fichier [06-champion-challenger.ipynb](/workspaces/learning-mlops/notebooks/06-champion-challenger.ipynb)