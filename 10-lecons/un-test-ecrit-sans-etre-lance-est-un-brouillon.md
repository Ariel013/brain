---
titre: Un test écrit sans être lancé est un brouillon, pas un filet
type: lecon
origine: FIBDA CONNECT — 2026-11-26
tags: [tests, e2e, agents, integration]
---

# Un test écrit sans être lancé est un brouillon, pas un filet

**Symptôme.** Des agents à qui l'on avait interdit Playwright (ports partagés)
livrent chacun « spec e2e écrite, à lancer à l'intégration ». À l'intégration :
4 specs neuves sur 7 échouent aux trois largeurs. Une seule révèle un défaut de
l'application (focus sur le mauvais champ en erreur) ; les trois autres testaient
mal (case cochée par défaut jamais décochée, contrôle des cibles qui mesurait les
libellés, état laissé en base par un essai précédent). La suite complète trouve en
plus 19 échecs sur des écrans existants. Ailleurs, un test d'intégration « renvoi »
restait vert même sans la garde qu'il devait prouver.

**Cause.** Un test jamais exécuté n'a jamais été confronté à l'application réelle :
il porte les hypothèses de son auteur, pas la vérité. Le rapport « écrit » se lit
comme « couvert ».

**Règle.** Un rapport distingue **« test écrit »** de **« test lancé : N/N »**.
Rien n'est déclaré couvert avant d'avoir tourné une fois contre l'application ; et
un test de garde se prouve en retirant la garde (il doit échouer).

Voir [[casser-le-test-expres]], [[des-tests-verts-ne-remplacent-pas-une-relecture-adverse]],
[[des-agents-paralleles-partagent-la-machine-pas-seulement-le-depot]].
