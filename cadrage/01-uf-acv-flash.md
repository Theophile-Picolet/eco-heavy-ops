# 01 — Unité fonctionnelle, composants, mécanismes d'impact et ACV flash

> Service étudié : **NorthStar Desk**, outil interne de supervision **fictif** (catégorie 3, repo miroir heavy-ops),
> en attendant un service réel. Les hypothèses d'usage sont marquées **(H)**.
> Les volumes sont **calculés à partir du code et des données réelles du repo** (script de calcul en annexe).

## 1. Unité fonctionnelle (UF)

> **« Superviser l'activité opérationnelle d'une équipe pendant une journée de travail de 8 h : suivre les
> indicateurs du tableau de bord, traiter les dossiers de la file active et consulter les tendances. »**

**Flux de référence pour 1 UF** = 1 utilisateur × 1 journée :

| Élément | Valeur |
|---|---|
| Onglet ouvert | 8 h (H) |
| Chargement initial de l'application | 1 |
| Changements d'écran | ~10 (H) |
| Dossiers consultés en détail | ~20 (H) |
| Fraîcheur attendue des indicateurs | ≤ 5 min (H) : contrainte de qualité de service à respecter |

**Mise à l'échelle (H)** : 40 utilisateurs × 220 jours = **8 800 UF/an**.

## 2. Composants mobilisés

| Tiers | Composants | Rôle dans l'UF |
|---|---|---|
| Terminal utilisateur | Ordinateur portable, écran externe, navigateur | Affiche l'interface, parse le JSON, calcule les agrégats, re-dessine les graphiques |
| Réseau | Wi-Fi/LAN d'entreprise, accès internet ou VPN vers l'hébergement | Transporte chaque rafraîchissement |
| Serveur | API Node/Express, lecture des données, logs | Lit et sérialise les données à chaque appel |
| Données | `records.json` (180 dossiers, ≈ 145 ko), `analytics.json` (16 séries, 80 logs) | Volume renvoyé à chaque appel |

## 3. Mécanismes d'impact (cause → effet → impact)

| # | Cause (dans le service) | Effet technique | Impact environnemental |
|---|---|---|---|
| M1 | Polling des 4 API toutes les 5 s, sur toutes les pages | ~23 000 requêtes et ~900 Mo par UF | Usage réseau + CPU serveur. Dimensionnement de l'infrastructure tiré vers le haut |
| M2 | Dossiers renvoyés en entier (notes + historique), sans pagination | ~90 % des dossiers transférés ne sont jamais affichés | Octets inutiles à chaque appel, multipliés par M1 |
| M3 | Agrégats recalculés et re-renders dans le navigateur à chaque appel | CPU et mémoire du terminal sollicités en continu | Consommation du terminal + **lenteur sur les machines anciennes, qui pousse à les renouveler** |
| M4 | Interface dense : 6 graphiques + 20 logs + listes sur le dashboard, ~370 éléments DOM | Rendu plus lourd | CPU et mémoire du terminal |
| M5 | Ressources non compressées, non minifiées, cache incomplet (constat GreenIT initial) | Volume transféré par chargement | Réseau |
| M6 | Log serveur à chaque requête | Écritures disque, stockage | Serveur (faible) |

## 4. ACV flash (simplifiée et qualitative)

Il ne s'agit pas d'une ACV complète : c'est une **matrice de hiérarchisation** qui croise les tiers et les phases du cycle de vie.
Elle sert à repérer où le service a de la prise.

Référence de cadrage : l'étude ADEME-Arcep sur l'empreinte du numérique en France montre que **la majorité des
émissions vient de la fabrication des terminaux** (les terminaux pèsent 65 à 90 % de l'empreinte selon les indicateurs).
Source : [Arcep — L'empreinte environnementale du numérique](https://www.arcep.fr/la-regulation/grands-dossiers-thematiques-transverses/lempreinte-environnementale-du-numerique.html).

| Tiers \ Phase | Fabrication | Usage | Prise du service (ce que l'équipe peut changer) |
|---|---|---|---|
| **Terminal** | 🔴 Fort (poste + écran, poids dominant) | 🟠 Moyen (8 h/jour d'onglet actif, CPU par M3/M4) | **Forte, indirecte** : un outil léger reste utilisable sur des postes anciens et retarde leur renouvellement |
| **Réseau** | 🟠 Moyen (équipements partagés) | 🟠 Moyen (volume M1 × M2) | **Forte** : volume et fréquence des échanges |
| **Serveur** | 🟡 Faible à moyen (partagé, mutualisé) | 🟠 Moyen (requêtes M1, sérialisation M2, logs M6) | **Forte** : moins d'appels = infrastructure plus petite |

**Lecture :**
1. Le levier le plus lourd (fabrication des terminaux) n'est pas dans le code, mais le code peut **éviter d'accélérer le renouvellement** : sobriété CPU/mémoire, compatibilité avec des machines anciennes.
2. Le levier le plus direct est **le volume et la fréquence des échanges** (M1 × M2). C'est là que l'état initial est le plus anormal.
3. La conversion de ces volumes en gCO2e n'est **pas faite ici** : les facteurs d'émission réseau/serveur varient trop selon les sources pour un service fictif. À faire avec un référentiel (Base Empreinte ADEME, NegaOctet…) sur le service réel. L'EcoIndex donne, lui, une estimation par page vue (voir les audits).

## 5. Quantification des flux de l'état initial

Mesures faites sur les données du repo :
- Un cycle de rafraîchissement (4 API) pèse **156 ko** en JSON non compressé (6,6 ko en gzip).
- Dont `/api/records` : **145 ko** pour 180 dossiers, dont 18 sont affichés.
- Une page de 20 dossiers sans notes ni historique pèserait **2,2 ko**.

| Indicateur par UF (8 h) | État initial |
|---|---:|
| Cycles de rafraîchissement | 5 761 (toutes les 5 s) |
| Requêtes API | ≈ 23 000 |
| Volume API transféré | ≈ 900 Mo (aucune compression) |
| Dossiers transférés / affichés | 180 / 18 |

**À l'échelle (H : 8 800 UF/an)** : environ **200 millions de requêtes et 7,9 To/an** pour un outil interne de 40 personnes.
C'est cet ordre de grandeur qui place M1 et M2 en tête des priorités.

La même méthode est appliquée à l'état après travaux dans [audit-final.md](../audit-final.md). Les cibles sont dans [04 — KPI](./04-kpi.md).

## 6. Priorités qui en découlent

| Priorité | Mécanisme visé | Pourquoi | US du backlog |
|---|---|---|---|
| P1 | M1 + M2 : fréquence et volume des échanges | Plus gros flux de l'UF | US2, US10, US11, US16 |
| P2 | M3 + M4 : CPU / mémoire du terminal | Lié au poids dominant de la fabrication des terminaux (durée de vie) | US12, US13, US17 |
| P3 | Sobriété fonctionnelle : ne transférer et n'afficher que l'utile | Réduit M2 et M4 à la source | US14 |
| P4 | M5 : compression, cache, minification | Bonnes pratiques de base | US1, US3 |
| Hors périmètre | SEO | Outil interne derrière login : pas d'enjeu d'éco-conception | US6 |

## Annexe — calcul

Calcul fait avec Python sur `data/records.json` et `data/analytics.json`, en sérialisation JSON compacte (comme `res.json` d'Express) et gzip niveau 6 :
- records 145 243 o / 5 385 o gzip ; analytics 7 589 o / 668 o ; dashboard 3 277 o / 429 o ; settings 101 o / 111 o → **156 210 o / 6 593 o par cycle**.
- Initial : 8 h × 3 600 / 5 s = 5 760 cycles + 1 chargement = 5 761 cycles × 4 requêtes = 23 044 requêtes ; 5 761 × 156 210 o ≈ 900 Mo.
- Formule générale : cycles = 1 + 28 800 s ÷ intervalle ; volume = somme des réponses réellement transférées (hors cache navigateur).

Suite : [02 — Méthode de mesure](./02-methode-mesure.md)
