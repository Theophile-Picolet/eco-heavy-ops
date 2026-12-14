# 04 — KPI de pilotage

> Les KPI sont choisis pour **suivre l'unité fonctionnelle** (une journée de supervision, voir [01](./01-uf-acv-flash.md)),
> et pas seulement un score de page. Chaque KPI est relié à un mécanisme d'impact (M1-M6) et à une US.
> Rôle de ce fichier : **définir** les indicateurs, leur base et leur cible. Les valeurs mesurées sont dans les audits.
> Méthode de mesure : [02](./02-methode-mesure.md). Les bases marquées « US9 » seront relevées en janvier avec le protocole.

## 1. Tableau de bord des KPI

| # | KPI | Définition / calcul | Outil | Base (initial) | Cible juin 2027 | Fréquence | Mécanisme · US |
|---|---|---|---|---:|---:|---|---|
| K1 | **Volume API par UF** | Octets d'API transférés pendant 8 h d'onglet ouvert. Mesure sur 10 min dans l'onglet Network, ×48 | DevTools Network + calcul | ≈ 900 Mo | ≤ 0,1 Mo **avec données à jour** | Mensuelle | M1, M2 · US11, US16 |
| K2 | **Requêtes API par UF** | Nombre d'appels API sur 8 h (même méthode) | DevTools Network | ≈ 23 000 | ≤ 100, 0 si onglet masqué | Mensuelle | M1 · US11 |
| K3 | **Taux d'utilité des données** | Dossiers affichés / dossiers transférés | Code + Network | 10 % (18/180) | 100 % (20/20) | À chaque livraison | M2 · US10 |
| K4 | **Poids de `/api/records`** | Taille de la réponse non compressée | Network | 145 ko | ≤ 5 ko | À chaque livraison | M2 · US10 |
| K5 | **EcoIndex moyen des 4 écrans** | Moyenne score + gCO2e par page vue, selon le protocole US9 | Extension GreenIT | 81,0 · 1,38 g | ≥ 85 · ≤ 1,20 g | Mensuelle | M4, M5 · US9, US14 |
| K6 | **DOM du dashboard** | Nombre d'éléments DOM après chargement des données | GreenIT | 366 | ≤ 250 | Mensuelle | M4 · US14 |
| K7 | **Temps CPU client** | Temps « scripting » sur 10 min d'usage (onglet Performance) | DevTools Performance | US9 | −50 % vs base | Mensuelle | M3 · US13 |
| K8 | **Performance sur poste ancien** | Lighthouse Performance sur le dashboard **connecté**, bridage CPU ×4 | Lighthouse | US9 | ≥ 90 | Mensuelle | M3, M4 · US17 |
| K9 | **JS transféré au démarrage** | JS gzip chargé jusqu'à l'affichage du dashboard | Network / build | ≈ 60 Ko (build) | ≤ 60 Ko (budget) | À chaque build | M3, M5 · US12, US17 |
| K10 | **Sobriété fonctionnelle** | Graphiques affichés par défaut / séries envoyées | Code | 6 / 16 | ≤ 3 / = affichées | À chaque livraison | M2, M4 · US14 |
| G1 | **Garde-fou : fraîcheur des données** | Âge maximum des indicateurs affichés | Test manuel | 5 s | ≤ 5 min | À chaque livraison | Qualité de service · US16 |
| G2 | **Garde-fou : parcours sans régression** | Parcours login → dashboard → table → détail → analytics → settings OK | Test manuel | ✅ | ✅ | À chaque livraison | — |

Les cibles K1 et G1 vont ensemble : un volume faible obtenu en figeant les données ne compte pas.

## 2. Pourquoi ces KPI

- **K1-K2** mesurent ce que l'EcoIndex ne voit pas : 8 h d'onglet ouvert. C'est le flux dominant de l'UF.
- **K3-K4-K10** mesurent la sobriété « à la source » : ne pas produire ni transférer ce qui n'est pas consulté.
- **K6-K7-K8-K9** visent le terminal, premier poste d'impact du numérique (fabrication). Un outil léger ne pousse pas à renouveler les postes.
- **K5** reste l'indicateur de référence partagé avec la formation, mesuré proprement.
- **G1-G2** empêchent d'obtenir un « bon » KPI en dégradant le service.
- Le score SEO n'est **pas** un KPI : hors périmètre pour un outil interne.
