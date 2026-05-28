# Analyse des indicateurs d’égalité femmes/hommes en entreprise avec KNIME

## Description
Ce projet consiste à analyser et visualiser les indicateurs clés relatifs à l’égalité femmes/hommes dans une entreprise, en utilisant KNIME pour automatiser la préparation, le traitement et l’exploration des données.

## Objectifs
Collecter et nettoyer les données issues de l’entreprise sur l’emploi, les salaires, et les promotions par genre.
Automatiser les calculs des indicateurs réglementaires liés à l’égalité professionnelle.
Visualiser les résultats pour identifier les axes d’amélioration.
Produire un rapport synthétique et accessible pour les décideurs.

## Instructions pour reproduire l’analyse
Ouvrir le workflow KNIME fourni dans le dossier /knime_workflows.
Charger les fichiers sources dans le dossier /data.
Vérifier les configurations des nœuds pour correspondre à vos données (nom colonne, formats).
Exécuter chaque étape du workflow de préparation jusqu’aux visualisations.
Exporter les résultats ou rapports générés à partir de KNIME.

## Outils utilisés
KNIME Analytics Platform.
Données au format CSV ou Excel.
Extensions KNIME pour visualisation et statistiques.

## Résultats techniques
Workflow KNIME complet automatisant le traitement et l’analyse des données.
Calcul précis des indicateurs réglementaires en matière d’égalité.
Visualisations claires et détaillées (graphes, tableaux) intégrées au workflow.
Rapport synthétique exportable et facilement communicable.

## Exemple d’organisation de workflow KNIME
#### Import de données
Nœud : File Reader ou Excel Reader
Objectif : Charger les fichiers CSV/Excel contenant les données RH (emploi, salaires, promotions).
Astuce : Configurer les types de colonnes avec soin pour faciliter les traitements.
#### Prétraitement des données
Nœuds : String Manipulation, Column Filter, Missing Value
Objectif : Nettoyer les données (gestion des valeurs manquantes, correction des formats, filtrage des colonnes inutiles).
Astuce : Documenter chaque étape pour trier les éventuels problèmes.
#### Calcul des indicateurs
Nœud : Math Formula, GroupBy
Objectif : Calculer les différents indicateurs réglementaires (écart salarial, taux de promotion, etc.) en regroupant par catégories (genre, service, etc.).
Astuce : Créer des variables intermédiaires pour clarifier les calculs.
#### Analyse statistique
Nœuds : Statistics, Correlation, Pivoting
Objectif : Explorer la distribution des données et identifier des corrélations significatives.
#### Visualisation
Nœuds : Bar Chart, Box Plot, Pie Chart
Objectif : Générer des graphiques dynamiques pour illustrer les indicateurs et faciliter la lecture.
Astuce : Paramétrer les légendes et couleurs pour une meilleure compréhension.
#### Export des résultats
Nœud : Excel Writer, Table Writer
Objectif : Exporter les données traitées et rapports pour diffusion.

### Conseils pour documenter ce workflow :
Inclure des captures d’écran des nœuds clés avec leurs paramètres.
Expliquer brièvement la fonction de chaque partie du workflow et son rôle dans le projet.
Noter les éventuels paramètres à ajuster selon les jeux de données.
Préciser la version de KNIME utilisée pour assurer la reproductibilité.
