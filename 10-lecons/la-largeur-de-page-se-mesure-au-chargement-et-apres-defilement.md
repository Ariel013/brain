---
titre: La largeur de page se mesure au chargement et après défilement, pas une seule fois
type: lecon
origine: Portfolio Den Loubota — 2026-11-30
tags: [front, mobile, responsive, recette]
---

# La largeur de page se mesure au chargement et après défilement, pas une seule fois

**Symptôme.** Un audit Playwright du matin donne `scrollWidth = 375` à 375 px :
« aucun débordement horizontal ». Le soir, en cherchant autre chose, la même
mesure faite **au chargement** donne **404 px**. Sur téléphone, le navigateur
élargit alors la page à 404 px et dézoome tout le site — en ligne depuis
quatre versions.

**Cause.** Des éléments animés dépassent de l'écran à certains moments
seulement : des titres qui glissent de ±28 px au défilement, un anneau 3D dont
les cartes partent sur les côtés. L'audit mesurait après avoir tout défilé, à
un instant où rien ne dépassait. Et les sections n'avaient aucune limite : le
moindre dépassement élargissait le document.

**Règle.** `document.documentElement.scrollWidth` se vérifie **au chargement**
et **après défilement**, à chaque largeur mobile. Toute section rogne son
dépassement horizontal (`section { overflow-x: clip }`, qui ne casse pas
`position: sticky` contrairement à `hidden`). Pour trouver le coupable : lister
les éléments dont `getBoundingClientRect().right` dépasse la largeur, hors
éléments `fixed`.

**Corollaire.** Une amplitude de mouvement en pixels fixes se proportionne à
l'écran : 28 px sont invisibles au bureau et mordent la marge de 20 px d'un
téléphone.

Voir [[un-ecran-mobile-se-teste-a-la-hauteur-visible-pas-seulement-a-la-largeur]], [[mesurer-l-outil-avant-de-conclure]].
