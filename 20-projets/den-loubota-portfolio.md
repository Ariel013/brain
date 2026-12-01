---
titre: Portfolio Den Loubota
type: projet
domaine: portfolio web d'un graphiste (Cotonou), projet client
statut: en ligne sur Vercel depuis le 2026-11-30 (v0.8), adresse publique non relevée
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

- 2026-11-30 : [[une-disposition-posee-par-script-existe-des-le-premier-rendu]],
  [[un-clip-path-d-animation-se-retire-a-la-fin]],
  [[la-largeur-de-page-se-mesure-au-chargement-et-apres-defilement]], et une
  huitième occurrence de [[arreter-un-processus-par-son-pid-pas-par-un-motif]].
- Restées locales (JOURNAL du projet) : `backdrop-filter` qui emprisonne un
  panneau `fixed` ; fente d'animation qui coupe les accents ; dans un conteneur
  qui défile, `perspective-origin` se compte depuis la boîte et non depuis le
  contenu défilé ; `scroll-padding` en % se rapporte au conteneur qui défile.

## Ce qui vaudrait d'être repris ailleurs

- **Images d'un client graphiste** : script à correspondance explicite
  source → nom de travail (2 400 px, WebP 90), sources hors git, puis
  `<Picture>` AVIF avec repli WebP. 51 Mo → 4 Mo versionnés. Piège mesuré :
  le repli par défaut d'Astro était PNG, jusqu'à 6,5 Mo par affiche.
- **Sliders sans bibliothèque, repli natif** : quatre mécaniques (anneau 3D,
  vitrine, pile, éventail) sur une même base, une rangée `scroll-snap` qui marche
  sans JavaScript ; la vitrine se calcule d'après le défilement natif, donc le
  doigt, le pavé tactile et la molette marchent sans code.
- **Une seule grammaire 3D** (constantes partagées, `data-carte3d`) : la
  demande « la 3D n'est pas homogène » venait de quatre réglages écrits à part.
- **Rythme de mise en ligne** : huit versions poussées sur `main` le même jour,
  aucune vue sur un vrai iPhone. À ne pas refaire : un aperçu `dev` regardé sur
  téléphone avant chaque remontée.
- **JSON unique `{fr, en}` validé au build** : une traduction manquante ou une
  image introuvable arrête le build avec le chemin fautif.
