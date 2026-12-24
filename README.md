# 🏥 Analyse Power BI : Achats, Ventes & Gestion des Risques (Machines Industrielles Hospitalières)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=postgresql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel%20Avancé-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX%20%26%20Power%20Query-0F2C59?style=for-the-badge)

---

## 📌 Contexte & Besoin
Dans le secteur des équipements industriels destinés aux hôpitaux (IRM, scanners, autoclaves, respirateurs, blocs opératoires), les cycles d’achat et de vente impliquent des montants élevés et des risques opérationnels critiques : **retards fournisseurs, dérive des coûts, anomalies de marge ou ruptures d'approvisionnement**.

L’objectif de ce projet est de **fiabiliser des données sources hétérogènes** et de concevoir un **tableau de bord décisionnel sous Power BI** permettant à la direction et aux équipes opérationnelles de sécuriser leurs décisions.

---

## 🛠️ Architecture & Modélisation des Données

Le modèle analytique repose sur un **schéma en étoile** optimisé pour le reporting et le *Time Intelligence* :

```mermaid
flowchart LR
    C["Dim_Calendrier"] --> A["Fait_Achats"]
    F["Dim_Fournisseurs"] --> A
    M["Dim_Machines"] --> A
    C --> V["Fait_Ventes"]
    M --> V
    CL["Dim_Clients"] --> V
```

### Structure du dépôt
| Dossier / Fichier | Description |
| :--- | :--- |
| [`01_Donnees_Brutes/`](01_Donnees_Brutes/) | Jeux de données CSV bruts (Achats, Ventes, Fournisseurs, Machines, Clients) |
| [`02_SQL/audit_et_nettoyage.sql`](02_SQL/audit_et_nettoyage.sql) | Script SQL d'audit qualité, détection d'anomalies et création de vues propres |
| [`03_PowerBI/Scripts_PowerQuery_M.txt`](03_PowerBI/Scripts_PowerQuery_M.txt) | Pipeline automatisé de nettoyage et transformation en langage M |
| [`03_PowerBI/Guide_PowerQuery_et_DAX.md`](03_PowerBI/Guide_PowerQuery_et_DAX.md) | Modèle en étoile et catalogue des mesures DAX (`_Mesures`) |
| [`03_PowerBI/Maquette_Dashboard_PowerBI.md`](03_PowerBI/Maquette_Dashboard_PowerBI.md) | Spécifications visuelles des 3 pages du rapport Power BI |

---

## 🧹 Nettoyage & Fiabilisation des Données (SQL & Power Query)
Les données brutes présentaient des défauts réalistes traités en amont :
- **Suppression des doublons** sur les identifiants de commandes et de ventes (`ACH-2024-010`, `ACH-2024-032`, `VNT-2024-001`).
- **Normalisation des formats de dates mixtes** (`YYYY-MM-DD` et `DD/MM/YYYY`) et gestion des dates de livraison manquantes.
- **Standardisation textuelle** des noms de fournisseurs (suppression des espaces superflus et harmonisation de la casse).
- **Traitement des valeurs nulles** sur les identifiants clients (`INCONNU`) pour éviter les pertes de lignes lors des jointures.

---

## 📊 Indicateurs Clés (KPI) & Détection des Risques (DAX)
- **Performance Financière :** Chiffre d'Affaires Net, Montant Total des Achats, Marge Brute (€ et %).
- **Risques Fournisseurs :** Délai moyen de livraison, Taux de retard (%), Indice de dépendance fournisseur (`Part Fournisseur %`).
- **Contrôle des Coûts & Marges :** Dérive de coût par rapport au coût standard (`Dérive Coût %`), détection automatique des ventes à marge critique (`< 5 %`) ou négative.

---

## 🖥️ Aperçu du Dashboard Power BI (3 Pages)

### 1. Vue Direction — Synthèse & Alertes
KPIs globaux, jauge d'objectif de marge, évolution CA vs Achats et top fournisseurs critiques.

![Vue Direction](assets/page1_direction.png)

### 2. Achats & Risques Fournisseurs
Matrice de risque (Dépendance vs Taux de retard), cascade des écarts de coûts par catégorie et statuts de livraison.

![Achats et Risques Fournisseurs](assets/page2_achats_risques.png)

### 3. Ventes, Marges & Anomalies
Carte géographique des ventes hospitalières, performance par établissement (CHU vs Privé) et tableau d'alerte sur les marges critiques.

![Ventes et Anomalies Marge](assets/page3_ventes_marges.png)

---

## ✅ Livrables & Résultats
- Base de données nettoyée, auditée en SQL et documentée.
- Pipeline Power Query réutilisable et modèle en étoile prêt à l'actualisation.
- Dashboard Power BI interactif facilitant l'identification rapide des fournisseurs à risque et des dérives de marge.

**Compétences mobilisées :** `Power BI` • `Nettoyage de données` • `Analyse de données` • `SQL` • `Excel avancé` • `KPI & Reporting`
