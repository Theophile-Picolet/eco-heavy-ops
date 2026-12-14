# 02 — Méthode de mesure

> Ce fichier décrit **comment** on mesure. Les **valeurs** sont dans [audit-initial.md](../audit-initial.md) (avant)
> et [audit-final.md](../audit-final.md) (après).

## 1. Outils et indicateurs

| Outil | Ce qu'il mesure | Limite |
|---|---|---|
| Lighthouse (DevTools Chrome) | Scores Performance / Accessibilité / Bonnes pratiques / SEO, FCP, LCP, TBT, CLS | Mesure un seul chargement de page |
| Extension GreenIT (EcoIndex) | Score A à G, eau (cl) et GES (gCO2e) par page vue, requêtes, poids, DOM, bonnes pratiques | Mesure un chargement de page, pas 8 h d'usage. Pas de note « A+ » |
| Calcul des flux par UF | Requêtes et volume API sur une journée de supervision | Méthode et calcul dans [01, annexe](./01-uf-acv-flash.md#annexe--calcul) |
| Build Vite | Taille des fichiers JS/CSS (brut et gzip) | Ne dit rien de l'usage réel |

## 2. Conditions des deux campagnes de mesure

| | Audit initial (11 juin 2026) | Audit final (3 juillet 2026) |
|---|---|---|
| Serveur | Serveur de **développement** Vite (fichiers non minifiés) | Build servi par `vite preview` (`localhost:4173`) |
| Cache navigateur | Vide | **Rempli** (0 requête, 0 Ko affichés par GreenIT) |
| Page mesurée par Lighthouse | Dashboard connecté | **Écran de connexion** |
| Pages secondaires (GreenIT) | Après navigation dans l'application monopage | Idem |

## 3. Lecture critique

Les mesures sont conservées telles quelles pour leur valeur pédagogique. Voici ce qu'il faut savoir pour les lire :

| Constat | Conséquence sur la comparaison |
|---|---|
| Passage du serveur de développement au build entre les deux audits | Une partie du gain (poids, requêtes, minification) vient de ce changement, pas des US |
| Cache rempli à l'audit final | Requêtes et poids finaux non comparables. Le score dépend alors surtout du DOM |
| Lighthouse final sur l'écran de connexion | Le 100/100 ne reflète pas le dashboard |
| Application monopage : GreenIT ne voit que ce qui est chargé après la navigation | Pages secondaires sous-estimées |
| L'EcoIndex ne voit pas le polling | D'où l'indicateur complémentaire « flux par UF » |

**Ce qui reste solide :** les tendances eau / GES par page, la correction des bonnes pratiques GreenIT, la taille des fichiers du build et les flux par UF, qui sont calculés.

## 4. Protocole à appliquer désormais (US9)

1. Mesurer **toujours sur un build** (`npm run build` puis `vite preview`), jamais sur le serveur de développement.
2. Cliquer sur **« Vider le cache navigateur »** dans GreenIT avant chaque mesure.
3. Mesurer **après connexion**, en chargeant directement l'URL de chaque page (`/`, `/table`, `/analytics`, `/settings`).
4. Faire **3 mesures** par page et retenir la **médiane**.
5. Lighthouse : profil par défaut, puis avec **bridage CPU ×4** pour le KPI « poste ancien ».
6. Flux par UF : relever 10 min dans l'onglet Network (requêtes API et octets transférés), puis multiplier par 48.
7. Noter la date, le commit et le navigateur à côté de chaque mesure.

Première application : re-mesurer l'état initial (commit `bfd4ea7`) et l'état actuel en janvier (voir [roadmap](./03-roadmap-6-mois.md)).
