---
titre: FIBDA CONNECT
type: projet
domaine: plateforme fédérale (FIBDA, Côte d'Ivoire) — registre, inscriptions en ligne, paiements, puis conduite des compétitions
statut: prototype d'inscription en ligne sur Vercel, présentation à la fédération le 2026-11-13
depot: ~/PROJETS/Fibda-connect
maj: 2026-11-11
---

# FIBDA CONNECT

**Ce que c'est.** La plateforme commune de la fédération, prévue pour plusieurs années. Le cahier des charges v1.0 (8 nov 2026, 46 pages) couvre registre, inscriptions, paiements, badges, conduite des quatre disciplines et réseau local. La v1 se limite au socle et aux inscriptions. Elle succède aux applications séparées [[fibda-bodybuilding]] et [[strongman]], qu'elle intégrera par adaptateur sans les réécrire.

**Stack.** Monorepo pnpm, Next.js 16 + next-intl, NestJS à venir, Zod partagé dans `packages/shared`, PostgreSQL + Prisma. Le prototype tourne sans API ni base : brouillon en mémoire, tout est signalé DÉMO.

**Les contraintes qui commandent le reste.** Le serveur est seul maître du numéro FIBDA et de toute autorisation. Isolation par édition, garantie par clés étrangères composites. Tout est documenté, mode d'emploi compris (ADR-028). Le cahier et les maquettes restent hors de Git, car une maquette contenait des fiches nominatives.

## Ce que ce projet a appris au coffre

Session du 2026-11-10 (lecture du kit, audit des maquettes, modèle, prototype, carte du parcours, mise en ligne) :

- [[un-bouton-qui-apparait-sous-le-doigt-recoit-le-second-appui]]
- [[un-champ-conditionnel-masque-se-purge-il-ne-se-cache-pas]]
- [[un-select-qui-agit-au-changement-agit-a-chaque-fleche]]
- seconde occurrence de [[un-refus-partage-le-predicat-de-ce-qu-il-protege]] (effacement d'erreurs par chemin exact)
- seconde occurrence de [[une-etape-de-recette-nommee-n-est-pas-une-etape-lancee]] (contrôle enchaîné au commit sans le bloquer)
- deux prérequis ajoutés à [[amorce-nouveau-projet]] : vérifier que la maquette contient l'écran prioritaire ; lire les fichiers reçus d'un tiers avant tout `git add`

Sessions du 2026-11-10 au 2026-11-11 (API, auth, Turnstile, nuits autonomes, intégration de l'ensemble) :

- [[un-test-de-concurrence-verifie-la-borne-pas-le-compte]]
- [[un-peripherique-simule-par-les-tests-ne-voit-pas-l-en-tete-qui-l-interdit]]
- [[un-en-tete-ajoute-par-les-tests-part-aussi-vers-les-tiers]]
- [[une-csp-du-premier-chargement-vaut-pour-toute-la-navigation-cote-client]]
- [[une-mise-a-jour-atomique-porte-sa-condition-d-arret]]

Session du 2026-11-26 (tout le cahier en périmètre, vague 1 de 7 agents parallèles, trois revues de sécurité) :

- [[des-agents-paralleles-partagent-la-machine-pas-seulement-le-depot]]
- [[un-test-ecrit-sans-etre-lance-est-un-brouillon]]
- troisième occurrence de [[un-worktree-d-agent-part-de-main-pas-de-la-branche-courante]] (corollaire élargi : ADR et questions se réservent par plage)
- la revue des coutures a encore payé : la purge (une branche) ignorait les tables des organisations et du compte d'athlète (deux autres branches), vu seulement à l'intégration

Session du 2026-11-28 (vague 2 de 9 lots, parcours unique par numéro, relais WhatsApp, trois mises en ligne dont deux correctifs urgents) :

- [[delivre-chez-le-fournisseur-ne-veut-pas-dire-recu]]
- [[une-fonction-sql-redefinie-par-deux-branches-garde-la-derniere]]
- [[une-donnee-posee-par-un-envoi-non-authentifie-est-une-proposition]]
- seconde occurrence de [[des-agents-paralleles-partagent-la-machine-pas-seulement-le-depot]] (la règle existait, absente des briefs)
- quatrième occurrence de [[lire-la-donnee-avant-l-hypothese]] (hypothèses fournies par moi)
- seconde occurrence de [[un-lien-venu-d-une-donnee-se-controle-sur-l-adresse-resolue]] (liste blanche contre liste noire)
- [[en-zsh-une-variable-path-ecrase-le-path]] (2026-12-01, vérification après mise en ligne)
- troisième occurrence de [[des-agents-paralleles-partagent-la-machine-pas-seulement-le-depot]] (2026-12-01 : 4 agents, mais suite complète encore dans le brief)
- méthode qui a tenu : une revue de sécurité indépendante par lot, puis une contre-revue ciblée des correctifs ; elle a trouvé 4 bloquants que les tests verts et l'auto-revue des agents n'avaient pas vus

Session du 2026-12-03 au 2026-12-04 (lot 3F résultats, billetterie selon les réponses de la FIBDA, pass entamé, formats réels des logiciels de bodybuilding et de strongman, mise en ligne `613f6bb4`) :

- [[une-reservation-retient-ce-qu-elle-a-pris]]
- seconde occurrence de [[lire-le-fichier-reel-avant-de-modeliser]] (contrat strongman supposé : zéro point lu, classeur complet avec coordonnées stocké)
- seconde occurrence de [[un-test-se-borne-a-son-propre-jeu-de-donnees]] et de [[un-test-qui-porte-la-formule-la-protege]]
- troisième occurrence de [[ce-que-l-ecran-promet-le-code-le-fait]]
- méthode qui a tenu : QA et design en parallèle sur chaque lot, puis seconde passe design ciblée ; la QA a prouvé le correctif ReDoS en remettant l'ancien parseur (test non terminé en 180 s)

## Ce qui vaudrait d'être repris ailleurs

- **Carte de décision interactive** pour un commanditaire : phases → points à trancher → options avec avantages, inconvénients et conséquences sur les autres phases. Chaque point est étiqueté « fixé par le cahier », « à décider » ou « proposition ». Synthèse imprimable, choix gardés dans l'appareil.
- **Prototype sans persistance mais pas jetable** : schémas et règles partagés, stockage derrière un contrat, en mémoire d'abord.
- **Revue des coutures après intégration** : chaque branche revue seule, puis une revue de sécurité dédiée aux points de contact entre branches (idempotence × routes publiques, proxy × IP cliente, CSP × script tiers). Elle a trouvé deux constats importants que les revues par branche n'avaient pas vus.
- **Revue en deux agents indépendants** (design, QA adverse) sur un serveur figé : 20 constats que les tests verts n'avaient pas vus.
