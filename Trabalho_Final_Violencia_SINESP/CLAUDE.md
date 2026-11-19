# CLAUDE.md — Contexte du projet Trabalho_Final_Violencia_SINESP

## 1. Cadre académique et règles méthodologiques
- **Discipline** : Ciência de Dados / Análise Exploratória (Trabalho Final Integrador).
- **Livrable unique** : `Trabalho_Final_Violencia_SINESP.ipynb` (carnet narratif reproductible avec sources, hypothèses, résultats, décisions et limites).
- **Règle d'intégrité IA** : Le binôme réalise d'abord l'exploration et les calculs manuellement ; Claude intervient ensuite pour la revue statistique, la vérification des modèles et la clarté visuelle.
- **Traitement des valeurs aberrantes** : Pour chaque anomalie ou rupture détectée, enregistrer la décision (Supprimer / Analyser / Conserver), la justifier par les données et noter les alternatives envisagées.

## 2. Jeu de données (`SINESP — Base VDE 2015–2026`)
- **Source** : Ministério da Justiça e Segurança Pública (SINESP / Base VDE — ocorrências criminais por UF et période).
- **Normalisation obligatoire** : Toujours rapporter les volumes bruts d'occurrences à la population de chaque État (taux pour 100 000 habitants via les estimations IBGE) avant toute comparaison inter-États.
- **Analyses prévues** :
  1. Audit qualité, traitement documenté des ruptures/manquants par UF et normalisation démographique.
  2. EDA comparative (ex. Santa Catarina vs reste du Brésil) et décomposition temporelle (tendance, saisonnalité, ACF/PACF).
  3. Tests d'hypothèses et régression explicative (croisement avec saisies d'armes/drogues et indicateurs socio-économiques IBGE).
  4. Investigation de causalité (biais d'enregistrement policier entre UFs, facteurs de confusion).
  5. Scénarios contrafactuels (« Et si... ? ») et validation prédictive chronologique stricte (*baseline* vs modèle temporel/régression avec *lags*, métriques MAE/RMSE/MAPE).
