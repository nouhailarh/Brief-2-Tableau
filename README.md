📊 Retail BI Project – Sales & Customer Dashboards
📌 Contexte du Projet

Dans le cadre d’un projet BI, nous agissons en tant qu’analyste de données pour une entreprise de retail souhaitant remplacer ses rapports Excel statiques par une solution Business Intelligence dynamique.

L’objectif est de concevoir deux tableaux de bord interconnectés :

📈 Sales Dashboard
👥 Customer Dashboard

Ces dashboards permettent d’analyser :

La performance annuelle (Year-over-Year)
La rentabilité
La fidélité client
Les tendances mensuelles et hebdomadaires

🎯 Objectifs du Projet

Traduire des exigences métier réelles en visualisations pertinentes

Implémenter des comparaisons dynamiques CY (Current Year) vs PY (Previous Year)

Utiliser des fonctions avancées Tableau :
LOD Expressions
Paramètres dynamiques
Calculs temporels
Fonctions de fenêtre (WINDOW, RANK, etc.)
Produire un design professionnel conforme aux standards UX/UI

🛠️ Outils Utilisés

Tableau Desktop / Tableau Public
GitHub (versioning & documentation)
Jira (gestion des tâches)
Dataset Retail (Orders, Customers, Products, Locations)

🏗️ Méthodologie

Le projet a été réalisé selon la méthodologie suivante :

1️⃣ Analyse des Exigences

Identification des KPIs
Choix des visualisations adaptées
Conception des maquettes
Définition de la palette de couleurs

2️⃣ Construction de la Source de Données

Connexion aux données
Vérification des types
Nettoyage et renommage des champs
Modélisation logique des tables

3️⃣ Construction des Graphiques

Création des champs calculés (CY, PY, YoY%)
Tests des calculs
Suppression des éléments inutiles
Formatage avancé (axes, tooltips, couleurs)

4️⃣ Construction des Dashboards

Structure en conteneurs
Distribution uniforme
Ajout de filtres dynamiques
Navigation entre dashboards
Ajout du paramètre de sélection d’année

📈 Sales Dashboard
🔹 KPI Overview

Total Sales (CY vs PY)
Total Profit (CY vs PY)
Total Quantity (CY vs PY)
Indicateur d’évolution (YoY %)

🔹 Tendances Mensuelles

Comparaison mensuelle CY vs PY
Identification visuelle des mois :

🔼 Maximum
🔽 Minimum

🔹 Comparaison par Sous-Catégorie

Sales CY vs PY
Profit CY vs PY

Analyse conjointe performance & rentabilité

🔹 Weekly Trends

Sales & Profit par semaine (CY)
Ligne de moyenne hebdomadaire
Mise en évidence des semaines :
Au-dessus de la moyenne
En-dessous de la moyenne

👥 Customer Dashboard
🔹 KPI Overview

Nombre total de clients (CY vs PY)
Total des commandes
Sales par client

🔹 Tendances Mensuelles Clients

Évolution mensuelle (CY & PY)
Identification des mois Min / Max

🔹 Distribution des Clients

Analyse de fidélité :

Nombre de clients ayant passé :
1 commande
2 commandes
3 commandes ou plus

🔹 Top 10 Clients

Affichage des 10 clients générant le plus de profit avec :

Rang
Nom
Nombre de commandes
Sales
Profit

Date dernière commande

🎨 Design & Interactivité
✅ Dynamisme

Paramètre permettant de sélectionner n’importe quelle année

Calcul automatique de l’année précédente

✅ Navigation

Boutons pour passer de :
Sales ➔ Customer
Customer ➔ Sales

✅ Filtres Globaux

Catégorie
Année
Région


🧮 Principaux Calculs Implémentés

Calcul dynamique CY
Calcul dynamique PY
YoY Growth %
Moyenne hebdomadaire (WINDOW_AVG)
Identification Max / Min (WINDOW_MAX / WINDOW_MIN)
LOD pour calculs clients (fidélité & segmentation)
RANK pour Top 10 Clients