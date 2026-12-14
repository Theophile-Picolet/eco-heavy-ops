# Audit final — heavy-ops (3 juillet 2026, après le sprint 0)

> Rôle de ce fichier : les **résultats obtenus** et le **gain de chaque modification**.
> Conditions de mesure et lecture critique : [cadrage/02 — Méthode de mesure](./cadrage/02-methode-mesure.md).
> Captures : `ecoIndex1/` (avant) et `ecoIndex2/` (après).

## 1. Comparaison avant / après

| Indicateur | Avant | Après | Évolution |
|---|---:|---:|---:|
| Score Lighthouse Performance | 88 | 100* | +12 |
| Score EcoIndex Dashboard | 67,27 (C) | 84,32 (A) | C → A |
| Score EcoIndex moyen (4 pages) | 81,0 | 89,7 | +8,7 pts |
| GES moyen par page vue | 1,38 gCO2e | 1,21 gCO2e | −13 % |
| Eau moyenne par page vue | 2,07 cl | 1,81 cl | −13 % |
| Poids de la page Dashboard | 2 316 Ko | 0 Ko** | non comparable |
| Nombre de requêtes Dashboard | 31 | 0** | non comparable |
| Temps de chargement (LCP) | 2,1 s | 0,5 s* | −1,6 s |
| **Requêtes API par UF** | ≈ 23 000 | ≈ 100 | −99,6 % |
| **Volume API par UF** | ≈ 900 Mo | ≈ 0,05 Mo | ≈ −100 %*** |

\* Lighthouse final lancé sur l'écran de connexion. \** EcoIndex final mesuré avec le cache rempli.
\*** Obtenu en partie grâce à un cache d'un an qui fige les données métier (voir US2 ci-dessous).

## 2. Mesures détaillées

### Lighthouse

<img src="ecoIndex2/scoreLightouse2.png" width=50%>

| Métrique | Avant | Après |
|---|---:|---:|
| Performance / Accessibility / Best Practices / SEO | 88 / 100 / 100 / 82 | 100 / 100 / 100 / 92 |
| First Contentful Paint | 1,1 s | 0,5 s |
| Largest Contentful Paint | 2,1 s | 0,5 s |
| Speed Index | 1,1 s | 0,5 s |
| Total Blocking Time / CLS | 0 ms / 0 | 0 ms / 0 |

### EcoIndex (GreenIT)

| Page | Score | Eau (cl) | GES (gCO2e) | Requêtes | Poids (Ko) | DOM |
|---|---|---|---|---|---|---|
| Dashboard | 67,27 (C) → 84,32 (A) | 2,48 → 1,97 (−21 %) | 1,65 → 1,31 (−21 %) | 31 → 0** | 2 316 → 0** | 366 → 374 |
| Table | 83,47 (A) → 88,04 (A) | 2,00 → 1,86 (−7 %) | 1,33 → 1,24 (−7 %) | 8 → 0** | 315 → 0** | 275 → 284 |
| Analytics | 86,16 (A) → 92,40 (A) | 1,92 → 1,73 (−10 %) | 1,28 → 1,15 (−10 %) | 4 → 1 | 157 → 1 | 238 → 114 |
| Settings | 87,12 (A) → 93,90 (A) | 1,89 → 1,68 (−11 %) | 1,26 → 1,12 (−11 %) | 22 → 0** | 316 → 0** | 105 → 112 |

<img src="ecoIndex2/ecoIndexDashboard2.png" width=50%>

Bonnes pratiques GreenIT désormais validées : cache-control, compression, minification, HTTP/2, aucune requête en erreur. Reste en échec : print CSS.

### Flux par UF (journée de supervision de 8 h)

| Indicateur | Avant | Après |
|---|---:|---:|
| Cycles de rafraîchissement | 5 761 (toutes les 5 s) | 97 (toutes les 5 min) |
| Requêtes API | ≈ 23 000 | ≈ 100 |
| Volume API transféré | ≈ 900 Mo | ≈ 0,05 Mo |
| Dossiers transférés / affichés | 180 / 18 | 180 / 18 |

Calcul après travaux (méthode de [cadrage/01](./cadrage/01-uf-acv-flash.md#annexe--calcul)) : 1 + 28 800 s ÷ 300 s = 97 cycles. Seul `/api/dashboard`
repart sur le réseau, les autres réponses venant du cache navigateur : ≈ 100 requêtes. Volume : 6,6 ko (premier chargement compressé) + 96 × 0,43 ko ≈ 48 ko.

### Build

| Fichier | Brut | gzip |
|---|---:|---:|
| `vendor-*.js` | 163,5 Ko | 53,4 Ko |
| `dashboard-*.js` | 19,7 Ko | 5,4 Ko |
| `index-*.js` | 1,0 Ko | 0,6 Ko |
| `table` / `analytics` / `settings-*.js` | 0,1 Ko chacun | 0,1 Ko |
| `index-*.css` | 7,3 Ko | — |

## 3. Changements effectués et gain de chaque US

### US1 — Découpage du bundle · commits `97fcfdd`, `7b272a0`
- **Changement :** suppression des fichiers passe-plat `App.tsx` et `styles.css`, imports directs dans `main.tsx`, fichier `vendor` isolé via `manualChunks` (`vite.config.ts`).
- **Gain :** React et le Router (163,5 Ko) restent en cache entre deux déploiements. Chaque mise à jour fait re-télécharger ~20 Ko au lieu de 181 Ko.
- **Limite :** le total JS ne baisse pas (~184 Ko brut, ~60 Ko gzip). L'alerte « 736 KiB inutilisés » venait du serveur de développement.

### US2 — Cache HTTP et rythme du polling · commit `7b272a0`
- **Changement (`backend/src/index.ts`, `OpsApp.tsx`) :**
  - session en `no-store` ;
  - `/api/records`, `/api/analytics` et `/api/settings` en cache 1 an `immutable` ;
  - autres API en `max-age=300` ;
  - fichiers statiques en cache 1 jour avec ETag ;
  - polling 5 s → 5 min.
- **Gain :** c'est la modification la plus efficace du sprint. Requêtes API par UF ≈ 23 000 → ≈ 100. La bonne pratique GreenIT « cache » est validée.
- **Limite :**
  - les données métier ne se mettent plus à jour ;
  - le cache des fichiers statiques est de 1 jour et non 1 an ;
  - `generatedAt` est toujours dans `/api/dashboard` ;
  - la page Settings affiche encore « 5000 ms ».

### US3 — Compression · commit `7b272a0`
- **Changement :** `res.json` compresse les réponses en Brotli ou gzip (niveau 6) selon l'en-tête `Accept-Encoding` du navigateur.
- **Gain :** un cycle de polling passe de 156 ko à 6,6 ko. Combiné à US2, le volume par UF passe de ≈ 900 Mo à ≈ 0,05 Mo.
- **Limite :** les fichiers statiques ne sont pas compressés par Express : la mesure finale passait par `vite preview`. `Content-Length` est calculé en caractères et non en octets.

### US4 — Chargement des pages à la demande · commit `4c7c01b`
- **Changement :** `React.lazy` + `Suspense` pour les 4 pages, fichiers `pages/*.tsx`, un fichier par page dans `manualChunks`.
- **Gain :** faible. À l'écran de connexion, 54 Ko gzip sont chargés au lieu de 60 Ko.
- **Limite :** les fichiers `pages/*.tsx` ne font que ré-exporter les composants de `OpsApp.tsx`. Tout le code reste dans `dashboard-*.js` (19,7 Ko), les autres fichiers pèsent 0,1 Ko.

### US5 — Throttle / debounce · commit `186b9b0`
- **Changement :** `frontend/src/lib/throttle.ts`. `throttle` limite à un appel toutes les N ms (bouton « Rafraîchir ») ; `debounce` attend N ms après la dernière action (champ de recherche).
- **Gain :** nul pour l'instant. Les fonctions ne sont appelées nulle part : le gain sur la fréquence des appels vient du polling (US2).

### US6 — SEO · commits `186b9b0`, `7c3daa0`
- **Changement :** `robots.txt` et `sitemap.xml` servis avec le bon `Content-Type`, route `GET /api/meta`, hooks `useMeta` / `usePageMeta` qui mettent à jour le titre, la description et les mots-clés.
- **Gain :** Lighthouse SEO 82 → 92. Erreurs robots.txt 17 → 0. Meta descriptions 0/4 → 4/4. Aucun gain environnemental.
- **Limite :** un appel `/api/meta` part à chaque changement de page. Pour un outil interne, `noindex` serait plus adapté.

### US7 et US8
Non réalisées. Le Server Push HTTP/2 a été retiré de Chrome, et la minification est déjà faite par le build Vite.

## 4. Problèmes qui restent à traiter

| Problème constaté | US du [backlog](./backlog.md) |
|---|---|
| Mesures avant / après pas prises dans les mêmes conditions | US9 |
| Données métier figées, cache et compression incomplets | US16 |
| Polling des 4 API sur toutes les pages, même quand l'onglet est masqué | US11 |
| 180 dossiers complets transférés pour 18 affichés | US10 |
| 16 séries envoyées pour 6 graphiques affichés, DOM de 374 éléments | US14 |
| Agrégats recalculés dans le navigateur, re-renders | US13 |
| Code des pages non découpé | US12 |
| Log serveur à chaque requête, appel `/api/meta` | US15 |
| Pas de print CSS | US18 |

## 5. Conclusion

Le sprint 0 a supprimé l'essentiel du gaspillage d'échanges : une journée de supervision passe d'environ **900 Mo et
23 000 requêtes** à **moins de 0,1 Mo et une centaine de requêtes**. L'EcoIndex progresse sur toutes les pages
(−7 % à −21 % de GES par page vue). Les bonnes pratiques GreenIT sont corrigées, sauf la print CSS.

Le travail n'est pas terminé pour autant : une partie du gain repose sur un cache qui fige les données, et les mesures finales
ne sont pas comparables aux mesures initiales. Ces deux points ouvrent la [roadmap](./cadrage/03-roadmap-6-mois.md).

**Leçons retenues**
1. Mesurer l'usage et pas seulement la page : l'EcoIndex ne voit pas 8 h de polling, qui est pourtant le premier flux de l'UF.
2. Mesurer dans les mêmes conditions : le passage du serveur de développement au build, ou du cache vide au cache rempli, pèse parfois plus que les optimisations.
3. Un gain qui dégrade le service n'en est pas un.
4. Tout ce que signale un outil n'est pas une priorité environnementale : le SEO améliore un score, pas l'empreinte.
