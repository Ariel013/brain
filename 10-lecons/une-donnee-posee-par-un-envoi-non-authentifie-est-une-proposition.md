---
titre: Une donnée posée par un envoi non authentifié sur une fiche existante est une proposition, jamais une écriture
type: lecon
origine: FIBDA CONNECT — 2026-11-28
tags: [securite, donnees-personnelles, formulaire, identite]
---

# Une donnée posée par un envoi non authentifié sur une fiche existante est une proposition, jamais une écriture

**Symptôme.** Pour fusionner deux formulaires, une étape « Complétez votre
fiche » remplissait les coordonnées manquantes d'un athlète déjà connu
pendant son inscription publique, identifiée par numéro + date de naissance.
Tests verts, revue du lot faite par l'agent. La revue indépendante a montré
le scénario : quiconque connaît ces deux valeurs (souvent publiques) pose SON
email, SON WhatsApp et se déclare personne à prévenir ; il reçoit ensuite
accusés et décisions, et c'est lui qu'on appellerait en cas d'accident. Le
back-office affichait ces contacts comme ceux de l'athlète. Le document de
sécurité du projet disait pourtant déjà « une personne retrouvée n'est jamais
modifiée par un envoi anonyme ».

**Cause.** « Remplir seulement les champs vides » avait l'air inoffensif :
aucune donnée écrasée. Mais un champ vide n'est pas un champ libre — c'est
celui que le titulaire n'a pas encore donné, donc le plus facile à occuper.
Et un premier correctif (« la proposition en attente occupe la case ») a
créé l'accaparement : le vrai titulaire n'était plus jamais interrogé.

**Règle.** Tout ce qu'un envoi non authentifié apporte sur une fiche existante
est une **proposition** : stockée à part, jamais utilisée pour un envoi, un
lien ou une décision, signalée « non confirmée », confirmée ou écartée par un
agent qui vérifie **par un canal déjà connu** (jamais en appelant la valeur
proposée). Une proposition en attente ne compte pas comme donnée présente ;
la plus récente remplace la précédente, tracée.

Voir [[le-client-n-est-jamais-une-autorite]],
[[des-tests-verts-ne-remplacent-pas-une-relecture-adverse]],
[[un-nom-exact-n-est-pas-une-identite]].
