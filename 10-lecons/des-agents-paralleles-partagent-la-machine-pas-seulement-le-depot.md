---
titre: Des agents parallèles partagent la machine, pas seulement le dépôt
type: lecon
origine: FIBDA CONNECT — 2026-11-26
tags: [agents, tests, performance, worktree]
---

# Des agents parallèles partagent la machine, pas seulement le dépôt

**Symptôme.** Sept agents lancés en même temps, chacun dans son worktree, chacun
chargé de finir par `pnpm check` (lint + types + toute la suite). Charge de la
machine entre 70 et 125 sur 8 cœurs pendant des heures. Les rapports reviennent
tous avec « suite rouge » : 31, 51, 68 tests web « timed out in 5000ms », workers
vitest qui ne démarrent pas, une suite API arrêtée à 3 000 s sans finir, deux agents
bloqués par le chien de garde du flux. Fichier par fichier, tout repassait vert.
Personne ne pouvait plus distinguer un vrai défaut d'un délai dépassé — et un vrai
défaut (un 500 sous charge) a d'abord été mis sur le compte de la charge.

**Cause.** Le worktree isole les fichiers, pas le processeur ni la mémoire. Sept
suites complètes simultanées, chacune avec ses conteneurs de base jetables,
dépassent ce que la machine peut faire dans les délais que les tests supposent.

**Règle.** Pendant une vague parallèle, **un agent ne lance que les tests des
fichiers qu'il touche** (plus lint et types) ; **la suite complète et les e2e
tournent une seule fois, à l'intégration**, par le coordinateur. Au plus 4 agents
qui codent en même temps sur une machine de poste.

**Corollaire.** Un échec « sous charge » n'est pas classé sans avoir été rejoué
seul : la correction de fiche en 500 était un vrai verrou tenu pendant un envoi
SMTP, trouvé ensuite par la revue de sécurité.

**Seconde occurrence (FIBDA CONNECT, 2026-11-28).** La règle était écrite depuis deux jours et je ne l'ai pas mise dans les briefs : huit agents, chacun avec `pnpm check` complet, charge jusqu'à 110 sur une machine de 8 cœurs et 7,6 Go (WSL, la moitié des 16 Go de l'hôte), trois passages perdus par lot, des lots de 3 à 4 heures. Corrigé en cours de route par une consigne envoyée à tous ; ce qui a vraiment marché : la phrase « tests ciblés seulement, liste-les dans ton rapport » **dans le brief initial**. Une règle du coffre qui n'entre pas dans le brief ne s'applique pas.

Voir [[un-worktree-d-agent-part-de-main-pas-de-la-branche-courante]],
[[un-rapport-d-agent-est-une-piste-pas-un-fait]], [[mesurer-l-outil-avant-de-conclure]].
