---
titre: Portfolio Den Loubota
type: projet
domaine: portfolio web d'un graphiste (Cotonou), projet client
statut: amorcé le 2026-11-30, première version construite, pas encore en ligne
depot: ~/PROJETS/Den_LOUBOTA_Portfolio
maj: 2026-11-30
---

# Portfolio Den Loubota

**Ce que c'est.** Le portfolio web bilingue FR/EN de Den Loubota, graphiste à
Cotonou : transposition d'un PDF de six pages (logos, packaging, affiches,
flyers) pour des clients d'Afrique de l'Ouest qui reçoivent le lien par
WhatsApp. Hébergement Vercel.

**Stack.** Astro 7 statique, Tailwind 4, contenu dans un JSON bilingue validé
par zod au build, GSAP + Lenis avec repli sans JavaScript. Images : copies
réduites versionnées, sources brutes hors dépôt.

## Ce que ce projet a appris au coffre

*(À remplir au fil des sessions.)*

- 2026-11-30, leçons locales candidates (pas encore montées) : un
  `backdrop-filter` sur l'en-tête rend un panneau `fixed` enfant prisonnier de
  sa hauteur ; une fente `overflow: hidden` d'animation de titre coupe les
  accents des capitales.

## Ce qui vaudrait d'être repris ailleurs

- **Images d'un client graphiste** : script à correspondance explicite
  source → nom de travail (2 400 px, WebP 90), sources hors git, puis
  `<Picture>` AVIF avec repli WebP. 51 Mo → 4 Mo versionnés. Piège mesuré :
  le repli par défaut d'Astro était PNG, jusqu'à 6,5 Mo par affiche.
- **JSON unique `{fr, en}` validé au build** : une traduction manquante ou une
  image introuvable arrête le build avec le chemin fautif.
