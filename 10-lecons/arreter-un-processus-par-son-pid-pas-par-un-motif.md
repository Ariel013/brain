---
titre: Un processus s'arrête par son PID, pas par un motif qui figure dans la commande
type: lecon
origine: Optimisation CV — 2026-10-20
tags: [shell, agents]
---

# Un processus s'arrête par son PID, pas par un motif qui figure dans la commande

**Symptôme.** Pour arrêter un serveur de développement, l'agent lançait
`pkill -f "next dev"; <suite du travail>` dans une même commande. La suite
(mise à jour du journal et de l'ADR) n'a jamais eu lieu : code de sortie 144,
sans message. Le travail a été cru fait jusqu'à ce qu'un `grep` le démente.

**Cause.** `pkill -f` compare le motif à la ligne de commande complète de
**tous** les processus — y compris le shell qui exécute la commande, puisque
le motif y figure. Il s'est tué lui-même.

**Règle.** Trouver le PID (`pgrep -f …` dans une commande à part, vérifier par
`ps -o pid,args`), puis `kill <PID>`. Et vérifier qu'une étape a eu lieu par
son effet (le fichier modifié), pas par l'absence d'erreur.

**Seconde occurrence — Portfolio, 2026-10-22.** Même chute, deux fois dans la
même session, malgré la note : `pkill -f "vite preview --port 4799"; rm …`
(le nettoyage n'a pas eu lieu), puis le « correctif »
`pgrep -f "vite preview --port 4799" | xargs -r kill; git commit …` — `pgrep -f`
voit lui aussi le shell qui porte le motif. Code 144, **le commit n'a pas eu
lieu** ; seul un `git log` relu juste après l'a montré.

**Troisième occurrence — NearYou, 2026-10-22.** `pkill -f "next dev" ; true`
en fin de commande de test : code 144. Les `curl` avaient tourné avant, rien
de perdu cette fois — mais la note existait et n'avait pas été lue avant de
coder, contrairement à la consigne de lire l'index des leçons d'abord.

**Quatrième occurrence — Portfolio, 2026-10-25.** `rm -rf …; pkill -f "vite
preview --port 4173"; git status --short` : code 144, l'état du dépôt n'a pas
été affiché. Rien de perdu, la commande a été relancée ; la suite de la
session a arrêté le serveur par `kill $(lsof -ti:4173)`, sans incident. Ce
même projet avait produit la deuxième occurrence trois jours plus tôt.

**Cinquième occurrence — CV interactif, 2026-10-25.** Deux fois `pkill -f
"next start" ; true` en fin de commande de build : code 144, le build suivant
n'a pas eu lieu. Autre face du même problème : un serveur lancé en
arrière-plan, « arrêté » avec sa tâche, a laissé un `next-server` enfant qui
tenait encore le port. Le serveur relancé échouait (`EADDRINUSE`), et c'est
l'ancien qui répondait. Seul `ss -ltnp | grep <port>` a montré le PID à
arrêter.

**Sixième occurrence — UKWC, 2026-11-11.** Deux fois dans la même session :
`sed … && pkill -f "nuxt dev" ; rm -rf public/_essai && npm run generate`
(code 144, ni nettoyage ni build), puis le « correctif »
`for p in $(pgrep -f "node.*nuxt.*dev"); do kill $p; done; rm …` — même chute,
le motif était dans la ligne. La note n'avait pas été relue avant de coder.
Ce qui a marché ensuite : `ps -eo pid,args | grep … | grep -v grep | awk
'{print $1}' > fichier` dans une commande, `xargs kill < fichier` dans une
autre.

**Septième occurrence — UKWC, 2026-11-14.** Pour arrêter un serveur statique
de vérification : `pkill -f "serve .output/public -l 4317"; cd … && git status`.
Code 144, `git status` jamais affiché. Rien de perdu (relancé), mais la note
existait et l'index n'avait pas été relu avant de coder, pour la troisième fois
sur ce même motif.

**Huitième occurrence — Portfolio Den Loubota, 2026-11-30.** Au moins six fois
dans la même session : `pkill -f "astro preview --port 4329"; python3 …` ou
`…; git status`. Code 144 à chaque fois ; deux fois, la mise à jour de la doc
qui suivait n'a pas eu lieu, rattrapée seulement parce que `git status` ne la
montrait pas. L'index des leçons n'avait pas été relu avant de coder.

**Corollaire.** Remplacer `pkill` par `pgrep | xargs kill` ne change rien tant
que le motif est dans la ligne. Le plus sûr : garder le PID au lancement
(`cmd & echo $!`), ou arrêter dans une commande qui ne fait **que** ça, puis
vérifier l'effet (`ss -ltnp | grep <port>`).

Voir [[une-etape-de-recette-nommee-n-est-pas-une-etape-lancee]], [[verifier-chaque-commit-du-decoupage]].
