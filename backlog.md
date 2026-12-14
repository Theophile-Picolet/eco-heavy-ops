# Backlog heavy-ops

## Contexte du projet

Le projet représente un outil interne avec login, dashboard, table volumineuse, analytics et paramètres.

> Rôle de ce fichier : **ce qu'il faut faire** (user stories, priorité, effort, statut).
> Chaque US est reliée à un mécanisme d'impact M1-M6 de l'[ACV flash](./cadrage/01-uf-acv-flash.md).
> Résultats des US réalisées : [audit-final.md](./audit-final.md#3-changements-effectués-et-gain-de-chaque-us) · planning : [roadmap](./cadrage/03-roadmap-6-mois.md) · KPI : [cadrage/04](./cadrage/04-kpi.md).

## Vue d'ensemble et priorisation

| US | Titre | Mécanisme | Statut | Priorité | Impact | Effort |
|---|---|---|---|---|---|---|
| US1 | Découpage du bundle (vendor) | M5 | ✅ Réalisée | — | Moyen | Faible |
| US2 | Cache HTTP + polling 5 s → 5 min | M1 | ✅ Réalisée → US16 | — | Fort | Faible |
| US3 | Compression des réponses | M5 | 🟡 Partielle → US16 | — | Moyen | Faible |
| US4 | Chargement des pages à la demande | M3 | 🟡 Partielle → US12 | — | Faible | Faible |
| US5 | Throttling / debouncing | M1 | 🟡 Partielle → US11 | — | Faible | Faible |
| US6 | SEO (robots, sitemap, meta) | — | ✅ Réalisée, **hors périmètre** | Basse | Nul | Faible |
| US7 | HTTP/2 Server Push | — | ❌ Abandonnée | — | — | — |
| US8 | Minification JS/CSS | M5 | ⚪ Sans objet (native au build) | — | — | — |
| **US9** | Protocole de mesure reproductible | Tous | 🔜 À faire | **Haute** | Indirect | 2 j |
| **US16** | Fiabiliser cache et compression | M1, M5 | 🔜 À faire | **Haute** | Fort | 2 j |
| **US11** | Rafraîchissement ciblé et conditionnel | M1, M3 | 🔜 À faire | **Haute** | Fort | 3 j |
| **US10** | Pagination serveur et dossiers allégés | M2 | 🔜 À faire | **Haute** | Fort | 4 j |
| **US14** | Sobriété fonctionnelle (graphiques, logs) | M2, M4 | 🔜 À faire | Moyenne | Fort | 3 j |
| **US13** | Agrégats côté serveur, moins de re-renders | M3 | 🔜 À faire | Moyenne | Moyen | 3 j |
| **US12** | Vrai découpage du code par page | M3 | 🔜 À faire | Moyenne | Moyen | 3 j |
| **US17** | Budget de performance « poste ancien » | M3, M4 | 🔜 À faire | Moyenne | Fort (indirect) | 2 j |
| **US15** | Logs serveur sobres | M6 | 🔜 À faire | Basse | Faible | 0,5 j |
| **US18** | Feuille de style d'impression | M4 | 🔜 À faire | Basse | Faible | 0,5 j |

### Matrice impact / effort (US restant à faire)

| | **Effort faible (≤ 2 j)** | **Effort moyen (3-4 j)** |
|---|---|---|
| **Impact fort** | US16, US9 (prérequis) → *à faire d'abord* | US11, US10, US14 → *cœur de la roadmap* |
| **Impact moyen / indirect** | US17 | US12, US13 |
| **Impact faible** | US15, US18 → *si le temps le permet* | — |

Effort total restant : **≈ 23 jours** de développement + **≈ 4 jours** de mesure et de bilan = **≈ 27 jours sur 6 mois** (≈ 1 jour par semaine pour un développeur).
Répartition par mois : [roadmap](./cadrage/03-roadmap-6-mois.md).

---

## US du sprint 0 (juin-juillet 2026)

Gain obtenu et limites de chaque US : résultat dans l'[audit final](./audit-final.md#3-changements-effectués-et-gain-de-chaque-us).

## User story 1 - Découpage du bundle (vendor chunk)

- Contexte: En tant qu'utilisateur, je souhaite ne pas re-télécharger toute l'application à chaque mise à jour afin que l'outil reste rapide et sobre.
- Objectif: Séparer les bibliothèques (React, Router) du code applicatif pour qu'elles restent en cache entre deux déploiements.
- Bonne pratique d eco-conception ciblee: Découpage du bundle et cache long des fichiers stables.
- KPI associe: JS re-téléchargé à chaque déploiement.
- Repo ou ecran concerne: `frontend/vite.config.ts`, `frontend/src/main.tsx`.
- Critere de reussite: Fichier `vendor` séparé et stable, fichiers passe-plat supprimés.
- Niveau de priorite: Haute — **Statut : réalisée**

## User story 2 - Cache HTTP et rythme de rafraîchissement

- Contexte: En tant qu'utilisateur qui garde l'outil ouvert toute la journée, je souhaite que l'application ne recharge pas sans cesse les mêmes données afin d'économiser le réseau et mon poste.
- Objectif: Ajouter des en-têtes de cache et espacer le polling (5 s → 5 min).
- Bonne pratique d eco-conception ciblee: Cache HTTP, réduction de la fréquence des échanges.
- KPI associe: Requêtes et volume API par UF (K1, K2).
- Repo ou ecran concerne: `backend/src/index.ts`, `frontend/src/OpsApp.tsx`.
- Critere de reussite: Polling à 5 min, en-têtes de cache présents, bonne pratique GreenIT « cache » validée.
- Niveau de priorite: Haute — **Statut : réalisée** (corrections dans US16)

## User story 3 - Compression des réponses

- Contexte: En tant qu'utilisateur sur un réseau d'entreprise chargé, je souhaite que les échanges soient légers.
- Objectif: Compresser les réponses en gzip / Brotli.
- Bonne pratique d eco-conception ciblee: Compression des ressources texte.
- KPI associe: Taux de ressources compressées (GreenIT), volume API par UF (K1).
- Repo ou ecran concerne: `backend/src/index.ts`.
- Critere de reussite: Réponses JSON et fichiers statiques compressés par le serveur.
- Niveau de priorite: Haute — **Statut : partielle** (statiques et `Content-Length` dans US16)

## User story 4 - Chargement des pages à la demande

- Contexte: En tant qu'utilisateur, je souhaite ne charger que le code de l'écran que j'utilise.
- Objectif: Charger chaque page avec `React.lazy()`.
- Bonne pratique d eco-conception ciblee: Découpage du code par route.
- KPI associe: JS chargé au démarrage (K9).
- Repo ou ecran concerne: `frontend/src/OpsApp.tsx`, `frontend/src/pages/*.tsx`.
- Critere de reussite: Code de chaque page dans son propre fichier.
- Niveau de priorite: Moyenne — **Statut : partielle** (fin dans US12)

## User story 5 - Throttling et debouncing

- Contexte: En tant qu'utilisateur, je souhaite que mes actions ne déclenchent pas d'appels inutiles.
- Objectif: Limiter la fréquence des appels déclenchés par l'interface.
- Bonne pratique d eco-conception ciblee: Throttling / debouncing.
- KPI associe: Appels déclenchés par interaction.
- Repo ou ecran concerne: `frontend/src/lib/throttle.ts`.
- Critere de reussite: Utilitaires branchés sur les interactions concernées.
- Niveau de priorite: Basse — **Statut : partielle** (branchement dans US11)

## User story 6 - SEO (robots.txt, sitemap, meta)

- Contexte: Ajoutée pour corriger les alertes SEO de Lighthouse.
- Objectif: Lighthouse SEO 82 → 95.
- Bonne pratique d eco-conception ciblee: Aucune directe.
- KPI associe: Lighthouse SEO.
- Repo ou ecran concerne: `backend/public/`, `frontend/src/hooks/`, `GET /api/meta`.
- Critere de reussite: robots.txt valide, meta description sur chaque page.
- Niveau de priorite: **Basse — hors périmètre** : outil interne derrière login, pas d'enjeu environnemental. **Statut : réalisée** (appel `/api/meta` à retirer dans US15)

## User story 7 - HTTP/2 Server Push — abandonnée

Technique retirée de Chrome. HTTP/2 se règle au niveau de l'hébergement, hors du périmètre du repo.

## User story 8 - Minification JS/CSS — sans objet

Déjà assurée par le build Vite.

---

## US à réaliser (roadmap janvier-juin 2027)

## User story 9 - Protocole de mesure reproductible

- Contexte: En tant qu'équipe, nous voulons comparer des mesures faites dans les mêmes conditions afin de piloter sur des chiffres fiables.
- Objectif: Écrire et appliquer un protocole unique, puis re-mesurer l'état initial et l'état actuel.
- Bonne pratique d eco-conception ciblee: Mesurer avant d'agir, toujours dans les mêmes conditions.
- KPI associe: Écart entre deux mesures successives du même état ≤ 2 points EcoIndex.
- Repo ou ecran concerne: `cadrage/02-methode-mesure.md`, scripts `npm run analyze` / `npm run lighthouse`.
- Critere de reussite: [Protocole](./cadrage/02-methode-mesure.md#4-protocole-à-appliquer-désormais-us9) appliqué, état initial et état actuel re-mesurés et publiés dans les audits.
- Niveau de priorite: Haute — Effort : 2 j — Mécanisme : tous

## User story 10 - Pagination serveur et dossiers allégés

- Contexte: En tant que superviseur, je veux voir la file active des dossiers sans télécharger les 180 dossiers et leur historique.
- Objectif: `GET /api/records?page=&limit=20` renvoie une liste allégée (sans notes ni historique). `GET /api/records/:id` renvoie le détail à la demande.
- Bonne pratique d eco-conception ciblee: Pagination côté serveur, ne transférer que ce qui est affiché.
- KPI associe: K3 taux d'utilité des données, K4 poids de `/api/records`.
- Repo ou ecran concerne: `backend/src/index.ts`, `TablePage`.
- Critere de reussite: Table et détail fonctionnels, navigation entre pages, aucune régression sur les agrégats du dashboard.
- Niveau de priorite: Haute — Effort : 4 j — Mécanisme : M2

## User story 11 - Rafraîchissement ciblé et conditionnel

- Contexte: En tant qu'utilisateur, je veux des indicateurs à jour sans que l'outil travaille quand je ne le regarde pas.
- Objectif: Ne rafraîchir que les données de la page affichée, seulement si l'onglet est visible (Page Visibility API), au rythme défini dans Settings. Bouton « Rafraîchir » limité avec `throttle()` (reprise de US5).
- Bonne pratique d eco-conception ciblee: Pas de polling en arrière-plan, rafraîchissement à la demande.
- KPI associe: K1 volume et K2 requêtes API par UF, garde-fou G1 fraîcheur.
- Repo ou ecran concerne: `frontend/src/OpsApp.tsx` (`loadAll`), `frontend/src/lib/throttle.ts`.
- Critere de reussite: Aucun appel quand l'onglet est caché, G1 respecté, Settings affiche la vraie valeur.
- Niveau de priorite: Haute — Effort : 3 j — Mécanisme : M1, M3

## User story 12 - Vrai découpage du code par page

- Contexte: En tant qu'utilisateur, je veux ne charger que le code de l'écran utilisé.
- Objectif: Déplacer chaque page et ses calculs dans son propre fichier (fin de US4).
- Bonne pratique d eco-conception ciblee: Découpage du code par route.
- KPI associe: K9 JS transféré au démarrage.
- Repo ou ecran concerne: `frontend/src/OpsApp.tsx`, `frontend/src/pages/*`.
- Critere de reussite: Chaque page dans son propre fichier, build vérifié, aucune régression.
- Niveau de priorite: Moyenne — Effort : 3 j — Mécanisme : M3

## User story 13 - Agrégats côté serveur, moins de re-renders

- Contexte: En tant qu'utilisateur sur un poste modeste, je veux une interface fluide toute la journée.
- Objectif: Calculer les synthèses par équipe et par statut côté serveur, une fois. Limiter les re-renders (`memo`, découpage de l'état global).
- Bonne pratique d eco-conception ciblee: Éviter les calculs répétés côté client.
- KPI associe: K7 temps CPU client.
- Repo ou ecran concerne: `OpsApp.tsx` (`useMemo` sur `records`), `backend/src/index.ts`.
- Critere de reussite: Mêmes valeurs affichées, temps CPU réduit.
- Niveau de priorite: Moyenne — Effort : 3 j — Mécanisme : M3

## User story 14 - Sobriété fonctionnelle (graphiques et logs)

- Contexte: En tant que superviseur, je veux voir l'essentiel en premier, et le détail seulement si j'en ai besoin.
- Objectif: Avec 2 ou 3 utilisateurs, valider les graphiques vraiment utiles. Afficher ≤ 3 graphiques par défaut, les autres à la demande. N'envoyer que les séries et les logs affichés.
- Bonne pratique d eco-conception ciblee: Sobriété fonctionnelle, ne pas produire ce qui n'est pas consulté.
- KPI associe: K6 DOM du dashboard, K10 sobriété fonctionnelle.
- Repo ou ecran concerne: `DashboardPage`, `AnalyticsPage`, `/api/dashboard`, `/api/analytics`.
- Critere de reussite: Choix validés par les utilisateurs (fictifs dans l'exercice), DOM réduit, aucune information critique perdue.
- Niveau de priorite: Moyenne — Effort : 3 j — Mécanisme : M2, M4

## User story 15 - Logs serveur sobres

- Contexte: En tant qu'exploitant, je veux des logs utiles, pas une ligne par requête.
- Objectif: Niveau de log configurable, pas de log par requête en production. Retirer l'appel `/api/meta` (voir US6).
- Bonne pratique d eco-conception ciblee: Limiter les écritures et le stockage inutiles.
- KPI associe: Lignes de log par UF (une par requête aujourd'hui) → 0 hors erreurs.
- Repo ou ecran concerne: `backend/src/index.ts`, `frontend/src/hooks/usePageMeta.ts`.
- Critere de reussite: Aucun log de routine en mode production.
- Niveau de priorite: Basse — Effort : 0,5 j — Mécanisme : M6

## User story 16 - Fiabiliser cache et compression

- Contexte: En tant qu'utilisateur, je veux des données à jour tout en gardant des échanges légers.
- Objectif: Données API en `no-cache` + `ETag` (réponse `304` si rien n'a changé). Fichiers hashés en cache 1 an `immutable`. `Content-Length` calculé en octets. Fichiers statiques compressés par le serveur (ou pré-compressés au build). Retirer `generatedAt`. Aligner `pollingMs` dans les données.
- Bonne pratique d eco-conception ciblee: Cache HTTP avec revalidation, compression complète.
- KPI associe: K1 volume API par UF, garde-fou G1 fraîcheur. Indicateur propre à l'US : part des réponses de polling en `304` ≥ 80 %.
- Repo ou ecran concerne: `backend/src/index.ts`, `data/analytics.json`.
- Critere de reussite: Une modification des données est visible au rafraîchissement suivant. GreenIT : cache et compression ✅ sur le serveur Express.
- Niveau de priorite: Haute — Effort : 2 j — Mécanisme : M1, M5

## User story 17 - Budget de performance « poste ancien »

- Contexte: En tant qu'organisation, nous voulons garder nos postes plus longtemps : l'outil doit rester fluide sur une machine de 5 ans.
- Objectif: Fixer et vérifier un budget sous bridage CPU ×4 dans Lighthouse, sur le dashboard connecté.
- Bonne pratique d eco-conception ciblee: Allonger la durée de vie des terminaux (premier poste d'impact dans l'ACV flash).
- KPI associe: K8 performance sur poste ancien, K9 JS transféré au démarrage.
- Repo ou ecran concerne: `scripts/lighthouse.mjs`, configuration du build.
- Critere de reussite: Budget écrit et vérifié à chaque mesure mensuelle.
- Niveau de priorite: Moyenne — Effort : 2 j — Mécanisme : M3, M4

## User story 18 - Feuille de style d'impression

- Contexte: En tant que superviseur, je veux imprimer une synthèse lisible sans gaspiller de papier.
- Objectif: Ajouter une feuille `@media print` qui masque navigation et graphiques décoratifs.
- Bonne pratique d eco-conception ciblee: Fournir une print CSS (seule bonne pratique GreenIT encore en échec).
- KPI associe: Bonne pratique GreenIT « print CSS » ❌ → ✅.
- Repo ou ecran concerne: `frontend/src/ops.css`.
- Critere de reussite: Impression du dashboard sur une page.
- Niveau de priorite: Basse — Effort : 0,5 j — Mécanisme : M4

## Notes

- Les mécanismes M1 à M6 sont définis dans [cadrage/01](./cadrage/01-uf-acv-flash.md).
- Les KPI K1-K10 et G1-G2 (définition, base, cible) sont dans [cadrage/04](./cadrage/04-kpi.md).
