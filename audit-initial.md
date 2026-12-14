# Audit initial — heavy-ops (11 juin 2026)

> Mesures conservées telles que relevées, sur le **serveur de développement** Vite (fichiers non minifiés),
> ce qui gonfle le poids et le nombre de requêtes. Conditions et lecture critique : [cadrage/02 — Méthode de mesure](./cadrage/02-methode-mesure.md).

## Phase 1: Mesure
### Mesure avec ligthouse
#### Score global lightouse:
<img src="ecoIndex1/scoreLightouse.png" width=50%>

#### Détail onglet performance de lightouse:
<img src="ecoIndex1/performanceLightouse.png" width=50%>

#### Détail onglet SEO de lightouse:
<img src="ecoIndex1/seoLightouse.png" width=50%>

### Mesure avec GreenIt
#### Page Acceuil (dahsboard)
<img src="ecoIndex1/ecoIndexDashboard.png" width=50%>

#### Page Table
<img src="ecoIndex1/ecoIndexTable.png" width=50%>

#### Page Analytics
<img src="ecoIndex1/ecoIndexAnalytics.png" width=50%>

#### Page Settings
<img src="ecoIndex1/ecoIndexSettings.png" width=50%>

## Phase 2: Diagnostic

#### Analyse de la performance (Lighthouse)

**Scores globaux:**
- Performance: 88/100 ⚠️
- Accessibility: 100/100 ✅
- Best Practices: 100/100 ✅
- SEO: 82/100 ⚠️

**Problèmes détectés:**
1. **Minify JavaScript** - Économies possibles: 757 KiB
2. **Reduce unused JavaScript** - Économies possibles: 736 KiB
3. **Page prevented back/forward cache restoration** - 1 raison d'échec
4. **Document does not have a meta description** - Impact SEO
5. **robots.txt is not valid** - 17 erreurs trouvées

#### Analyse EcoIndex (GreenIt)

**Synthèse par page:**

| Page | Score | Eau (cl) | GES (gCO2e) | Requêtes | Taille page | DOM | État |
|------|-------|---------|-----------|----------|------------|-----|------|
| Dashboard | C (67.27) | 2.48 | 1.65 | 31 | 2316 Ko | 366 | moyen |
| Table | A (83.47) | 2.00 | 1.33 | 8 | 315 Ko | 275 | moyen |
| Analytics | A (86.16) | 1.92 | 1.28 | 4 | 157 Ko | 238 | bon |
| Settings | A (87.12) | 1.89 | 1.26 | 22 | 316 Ko | 105 | bon |

**Problèmes identifiés (Bonnes pratiques):**

**Critiques (présents sur plusieurs pages):**
1. ❌ **Compression des ressources** - 0% compressées (Impact majeur)
2. ❌ **Minification CSS/JS** - 8/9 non minifiés (Dashboard)
3. ❌ **HTTP/2 vs HTTP/1** - Ressources en HTTP/1

**Importants:**
4. ⚠️ **Ressources statiques avec cache-control insuffisant** (6/13 manquantes)
5. ⚠️ **Pas de print CSS fourni**

**Moyens:**
6. ℹ️ **Page Accueil (dashboard) surchargée** - 31 requêtes, 2316 Ko (vs 4-22 ailleurs)
7. ℹ️ **Cookies statiques** - Présents sur la page Accueil (13 ressources, 0.5Kc)

#### Analyse Anti-patterns (INDEX.md)

Basé sur les objectifs pédagogiques, les anti-patterns détectés:

1. **Gros datasets chargés d'un coup** 
   - Evidence: Page du dashboard (accueil) avec 2316 Ko et 366 DOM elements
   - Impact: Score EcoIndex C au lieu de A

2. **Polling agressif ou trop de requêtes HTTP**
   - Evidence: Page Accueil avec 31 requêtes (vs 4-22 sur autres pages)
   - Impact: Augmentation du GES et de la consommation d'eau

3. **Ressources non optimisées**
   - Evidence: 0% compression, 8/9 CSS/JS non minifiés
   - Impact: Poids page excessif

#### Flux sur une journée d'usage

L'EcoIndex ne voit pas le polling. Sur une journée de supervision (UF), l'état initial représente **≈ 23 000 requêtes API et ≈ 900 Mo transférés**.
Calcul : [cadrage/01 — UF et ACV flash](./cadrage/01-uf-acv-flash.md#5-quantification-des-flux-de-létat-initial).

---

Suite : objectifs et choix des US dans [plan.md](./plan.md) · actions dans [backlog.md](./backlog.md) · résultats dans [audit-final.md](./audit-final.md).
