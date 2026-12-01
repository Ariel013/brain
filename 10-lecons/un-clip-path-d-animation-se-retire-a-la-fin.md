---
titre: Un clip-path d'animation se retire à la fin, sinon il rogne l'ombre
type: lecon
origine: Portfolio Den Loubota — 2026-11-30
tags: [front, animation, css]
---

# Un clip-path d'animation se retire à la fin, sinon il rogne l'ombre

**Symptôme.** Le portrait de l'accueil, carte aux coins arrondis avec une ombre
portée, montre de petits coins gris **carrés** sous ses angles. Visible
seulement de près, et seulement depuis qu'un relief 3D avait été ajouté à côté.

**Cause.** L'animation d'ouverture dévoilait le portrait avec
`clip-path: inset(100% … round 1.75rem)` → `inset(0% … round 1.75rem)` et
laissait la valeur finale en place. Un `clip-path` découpe tout ce que
l'élément peint, **ombre comprise** : l'ombre, qui déborde de la boîte, était
coupée net au rectangle. Mesuré en retirant tour à tour l'ombre puis le
clip-path : seul le second fait disparaître le défaut.

**Règle.** Un `clip-path` (ou `mask`) qui sert à une animation est retiré à la
fin (`clearProps: 'clipPath'` avec GSAP). L'arrondi permanent reste porté par
`border-radius` + `overflow: hidden`, qui laissent l'ombre dehors.

Voir [[une-disposition-posee-par-script-existe-des-le-premier-rendu]].
