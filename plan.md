# Plan d'action — sprint 0 (juin-juillet 2026)

> Rôle de ce fichier : ce qui était **prévu** avant les modifications (US retenues, ordre, résultats attendus).
> Ce qui a été **obtenu** est dans [audit-final.md](./audit-final.md). La suite est planifiée dans la [roadmap 6 mois](./cadrage/03-roadmap-6-mois.md).

## 1. Stratégie

Corriger d'abord les mauvaises pratiques signalées par l'[audit initial](./audit-initial.md), du plus gros gain attendu au plus petit,
et garder la minification pour la fin afin d'éviter de refaire le travail.

## 2. US retenues, ordre et modifications prévues

| Ordre | US | Problème relevé à l'audit initial | Modifications prévues | Résultat attendu |
|---|---|---|---|---|
| 1 | US1 Découpage du bundle | « 736 KiB de JS inutilisé » | Supprimer les fichiers passe-plat, isoler les bibliothèques dans un fichier `vendor` | Lighthouse Performance +5 |
| 2 | US2 Cache + polling | 6/13 ressources sans cache, 4 API rappelées toutes les 5 s | En-têtes Cache-Control / ETag, polling plus espacé | −40 à −60 % de requêtes |
| 3 | US3 Compression | 0 % des ressources compressées | gzip / Brotli côté serveur | −50 % de volume transféré |
| 4 | US4 Pages à la demande | Dashboard : 31 requêtes, 2 316 Ko, 366 éléments DOM | `React.lazy` par page | Dashboard C → B, 31 → 15 requêtes |
| 5 | US5 Throttle / debounce | Appels répétés | Utilitaires `throttle` / `debounce` | −30 à −50 % d'appels redondants |
| 6 | US6 SEO | Pas de meta description, robots.txt invalide (17 erreurs) | robots.txt, sitemap, meta par page | SEO 82 → 95 |
| — | US7 HTTP/2 Server Push | Ressources en HTTP/1 | — | Non retenue pour ce sprint |
| — | US8 Minification | 8/9 fichiers non minifiés | À faire en dernier | Fichiers minifiés |

Le détail de chaque US (KPI, critère de réussite, priorité) est dans le [backlog](./backlog.md).

## 3. Objectifs chiffrés du sprint

| Indicateur | Initial | Objectif |
|---|---:|---:|
| Lighthouse Performance | 88 | 95 |
| Lighthouse SEO | 82 | 95 |
| EcoIndex Dashboard | C (67,27) | B |
| EcoIndex Table / Analytics / Settings | A | A, score ≥ 90 |
| Requêtes Dashboard | 31 | 15 |
| Poids Dashboard | 2 316 Ko | 800 Ko |
| DOM Dashboard | 366 | 200 |
| Ressources compressées / minifiées | 0 % / 1 sur 9 | 100 % / 100 % |

## 4. Vérifications prévues pour chaque modification

- L'application continue de fonctionner (connexion, dashboard, table, analytics, paramètres).
- Le besoin utilisateur reste satisfait.
- Le gain est mesuré avec les mêmes outils qu'à l'audit initial.
