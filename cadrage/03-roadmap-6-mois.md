# 03 — Plan d'action et roadmap sur 6 mois (janvier → juin 2027)

> Point de départ : US1 à US6 réalisées pendant le **sprint 0** (juin-juillet 2026). Voir [backlog](../backlog.md).
> Ressources (H) : **1 développeur, ≈ 1 jour par semaine** consacré à l'éco-conception, soit ≈ 27 jours sur 6 mois.
> Chaque mois se termine par une **mesure** selon le protocole US9 et une mise à jour des [KPI](./04-kpi.md).

## 1. Logique d'enchaînement

1. **Fiabiliser avant d'optimiser** (janvier) : on ne peut piloter que sur des mesures comparables, et le gain actuel repose sur un cache qui fige les données.
2. **Attaquer le plus gros flux** (février-mars) : fréquence (mécanisme M1) puis volume (M2) des échanges, priorité P1 de l'ACV flash.
3. **Alléger le terminal** (avril-mai) : CPU, DOM, sobriété fonctionnelle, budget « poste ancien » (P2-P3).
4. **Mesurer, capitaliser, transférer** (juin) vers le service réel.

## 2. Roadmap

| Mois | Thème | US | Effort | Résultat attendu (KPI de [04](./04-kpi.md) atteints) | Jalon |
|---|---|---|---:|---|---|
| **Janvier** | Fiabiliser la mesure et le cache | US9, US16, US15 | 4,5 j | Mesures comparables. K1 tenu **avec** G1 (données à jour) | Audits re-mesurés selon le [protocole](./02-methode-mesure.md#4-protocole-à-appliquer-désormais-us9) |
| **Février** | Rafraîchir moins et mieux | US11, US10 (API) | 5 j | K2, aucun appel onglet masqué, G1 | Démo du rafraîchissement ciblé |
| **Mars** | Transférer seulement l'affiché | US10 (front) + mesure mi-parcours | 3 j | K3, K4 | **Revue mi-parcours** des KPI |
| **Avril** | Sobriété fonctionnelle et CPU | US14, US13 | 6 j | K6, K7, K10 | Atelier de validation avec les utilisateurs |
| **Mai** | Durée de vie des terminaux | US12, US17, US18 | 5,5 j | K8, K9, print CSS validée | Budget de performance vérifié |
| **Juin** | Bilan et transfert | Mesure finale, ACV flash v2, retour d'expérience | 3 j | Tous les KPI mesurés, bilan dans l'audit final | Restitution finale |
| | | **Total** | **27 j** | | |

```mermaid
gantt
    title Roadmap éco-conception heavy-ops (janvier - juin 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Fiabiliser
    US9 Protocole de mesure        :m1a, 2027-01-04, 14d
    US16 Cache et compression      :m1b, 2027-01-11, 14d
    US15 Logs sobres               :m1c, 2027-01-25, 5d
    section Échanges
    US11 Rafraîchissement ciblé    :m2a, 2027-02-01, 21d
    US10 Pagination (API puis UI)  :m2b, 2027-02-15, 35d
    Revue mi-parcours              :milestone, 2027-03-29, 0d
    section Terminal
    US14 Sobriété fonctionnelle    :m4a, 2027-04-01, 21d
    US13 Agrégats serveur          :m4b, 2027-04-12, 18d
    US12 Découpage par page        :m5a, 2027-05-03, 18d
    US17 Budget poste ancien       :m5b, 2027-05-17, 10d
    US18 Print CSS                 :m5c, 2027-05-24, 5d
    section Bilan
    Mesure finale et retex         :m6, 2027-06-01, 21d
```

## 3. Effort / résultat

| Bloc | Effort | Résultat | Rapport |
|---|---:|---|---|
| Janvier — fiabiliser | 4,5 j | Mesures crédibles, données à jour sans perdre le gain de volume | ⭐⭐⭐ indispensable |
| Février-mars — échanges | 8 j | Plus d'échanges en arrière-plan, on ne transfère que ce qui est affiché | ⭐⭐⭐ |
| Avril — sobriété / CPU | 6 j | Interface plus légère et plus lisible, moins de calcul sur le poste | ⭐⭐ |
| Mai — terminal | 5,5 j | Outil fluide sur un poste ancien (levier fabrication) | ⭐⭐ gain indirect mais important |
| Juin — bilan | 3 j | Démarche reproductible sur le service réel | ⭐⭐ |

## 4. Risques et parades

| Risque | Parade |
|---|---|
| La sobriété dégrade le service (données périmées, info manquante) | KPI garde-fou « fraîcheur ≤ 5 min ». Validation utilisateurs en avril |
| Mesures non comparables d'un mois à l'autre | Protocole US9 obligatoire, médiane de 3 mesures |
| Temps alloué grignoté par d'autres priorités | Ordre impact/effort : si un mois saute, janvier à mars suffisent pour l'essentiel du gain |
| Volumes du repo (180 dossiers) non représentatifs d'un service réel | Raisonner en ratios (transféré/affiché, requêtes/UF) plutôt qu'en valeurs absolues |

## 5. Définition de « terminé » pour chaque US

- L'application fonctionne sans régression (parcours login → dashboard → table → détail → analytics → settings).
- Le KPI de l'US est mesuré selon le protocole US9 et reporté dans l'[audit final](../audit-final.md).
- Commit dédié, au format `feat(usXX): …` ou `fix(usXX): …`.

Suite : [04 — KPI](./04-kpi.md)
