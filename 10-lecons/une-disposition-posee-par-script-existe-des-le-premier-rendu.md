---
titre: Une disposition posée par script existe dès le premier rendu, avant toute mesure
type: lecon
origine: Portfolio Den Loubota — 2026-11-30
tags: [front, animation, performance, cls]
---

# Une disposition posée par script existe dès le premier rendu, avant toute mesure

**Symptôme.** Deux défauts dans la même soirée, sur des sliders qui changent de
forme quand JavaScript tourne (rangée qui défile → pile de cartes, éventail).
D'abord, un audit Playwright mesure un saut de mise en page de **0,669** au
bureau (bon : < 0,1), alors que rien ne bouge à l'œil sur un poste rapide.
Ensuite, une section entière (titre, texte, cartes) reste **invisible** quand
on y arrive en défilant : ses animations d'apparition ne se déclenchent jamais.

**Cause.** Une seule, vue sous deux angles. Le HTML est rendu en rangée, puis
le module des sliders ajoute une classe qui le transforme en pile : la page
change de hauteur **après** le premier affichage (le saut), et **après** que le
module d'animation a calculé les positions de déclenchement au défilement
(GSAP ScrollTrigger). Ces positions décrivaient l'ancienne page ; la section
déclenchait plus bas qu'elle ne se trouvait.

**Règle.** Toute disposition que JavaScript impose s'écrit **en CSS**, sous une
classe que le `<head>` pose sur `<html>` avant le premier rendu (`.defilants`
si JS tourne, `.relief3d` si les animations sont permises), avec un filet qui
la retire si le module ne démarre pas dans les 2,5 s. Le JS ne fait plus que
du `transform`, qui ne déplace rien dans la page.

**Corollaire.** Un module qui change la mise en page se charge **avant** celui
qui la mesure. Et un test d'apparition au défilement se fait **à la molette**,
pas par un saut (`scrollTo`) : avec un défilement doux (Lenis), le saut laisse
les déclencheurs muets et fait croire à un bug qui n'existe pas, ou en cache un.

Voir [[regarder-l-application-fait-partie-de-la-recette]], [[une-propriete-de-colonne-ne-survit-pas-a-une-rangee]].
