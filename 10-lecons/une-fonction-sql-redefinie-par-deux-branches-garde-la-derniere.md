---
titre: Une fonction SQL redéfinie par deux branches garde la dernière migration — l'union se fait à la main, avec un test qui la prouve
type: lecon
origine: FIBDA CONNECT — 2026-11-28
tags: [migrations, postgresql, integration, agents]
---

# Une fonction SQL redéfinie par deux branches garde la dernière migration — l'union se fait à la main, avec un test qui la prouve

**Symptôme.** Deux lots parallèles (reconnaissance des étrangers, délégations)
ajoutaient chacun leurs tables aux fonctions de conservation
`person_last_activity` et `person_retention_on_hold`, par
`CREATE OR REPLACE FUNCTION` dans leur propre migration. Chaque branche était
verte seule. Après la fusion, Git n'a signalé aucun conflit (deux fichiers de
migration distincts), lint, types et `migrate diff` étaient propres — et un
seul test, dans la suite de l'autre lot, est passé au rouge : les demandes
d'étrangers en attente ne retenaient plus la fiche de la purge à cinq ans.

**Cause.** `CREATE OR REPLACE` n'additionne pas : la migration appliquée en
dernier remplace le corps entier. Celle du second lot, écrite sans connaître
le premier, effaçait silencieusement ses ajouts. Le conflit était réel mais
invisible pour Git, qui compare des fichiers, pas des objets de la base.

**Règle.** Avant de fusionner des branches parallèles, lister les objets SQL
redéfinis par plus d'une (fonctions, vues, déclencheurs, politiques). Pour
chacun : une migration plus récente qui en écrit l'**union**, et un test par
contributeur qui échoue sans elle. Dans le brief des agents parallèles :
nommer ces objets partagés et dire qui les redéfinit.

Voir [[un-worktree-d-agent-part-de-main-pas-de-la-branche-courante]],
[[casser-le-test-expres]], [[une-reference-ajoutee-relance-le-test-de-suppression-de-la-table-visee]].
