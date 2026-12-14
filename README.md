# heavy-ops

## Contexte pedagogique

Repo miroir pedagogique d un dashboard metier / SaaS interne. Il permet d observer les effets d un polling agressif, de gros datasets charges d un coup, de calculs inutiles cote client et d une interface trop dense.

Ce projet est volontairement fonctionnel mais non optimise. Il sert de support d analyse et d experimentation dans un cadre de formation.

## Livrables du projet d'éco-conception

Service étudié : **NorthStar Desk**, outil interne de supervision **fictif** (catégorie 3 : dashboard / SaaS interne).
Chaque fichier a un seul rôle. Ordre de lecture :

| # | Fichier | Rôle |
|---|---|---|
| 1 | [cadrage/01-uf-acv-flash.md](./cadrage/01-uf-acv-flash.md) | Pourquoi agir : unité fonctionnelle, mécanismes d'impact, ACV flash, priorités |
| 2 | [cadrage/02-methode-mesure.md](./cadrage/02-methode-mesure.md) | Comment mesurer : outils, conditions, lecture critique, protocole |
| 3 | [audit-initial.md](./audit-initial.md) | État de départ : mesures et diagnostic |
| 4 | [plan.md](./plan.md) | Ce qui était prévu pour le sprint 0 : US retenues, ordre, objectifs |
| 5 | [audit-final.md](./audit-final.md) | Ce qui a été obtenu : avant / après et gain de chaque modification |
| 6 | [backlog.md](./backlog.md) | Ce qu'il faut faire : user stories, priorité, effort, statut |
| 7 | [cadrage/03-roadmap-6-mois.md](./cadrage/03-roadmap-6-mois.md) | Quand : planning janvier-juin 2027, effort / résultat, risques |
| 8 | [cadrage/04-kpi.md](./cadrage/04-kpi.md) | Comment piloter : indicateurs, base, cible |

## Perimetre fonctionnel

- Login
- Dashboard principal
- Table de donnees
- Graphiques / analytics
- Parametres

## Anti-patterns presents

- polling agressif
- gros datasets charges d un coup
- graphiques inutiles
- re-renders frequents
- calculs client inutiles
- aucune pagination efficace
- appels repetes
- logs bavards

## Lancement

`npm install`

`npm run dev`

Frontend: http://localhost:5173

Backend: http://localhost:4100

## Mesure et outillage

- Lighthouse sur dashboard
- charge CPU et memoire dans le navigateur
- nombre d appels repetes en reseau
- temps de rendu et ressenti utilisateur

### Commandes utiles

- `npm run analyze`
- `npm run lighthouse`
- Lighthouse dans le navigateur Chrome
- EcoIndex via l'extension ou le site dedie
