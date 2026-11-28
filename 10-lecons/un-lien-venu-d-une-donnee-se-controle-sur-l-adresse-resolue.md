---
titre: Un lien venu d'une donnée se contrôle sur l'adresse résolue, pas sur son texte
type: lecon
origine: Optimisation CV — 2026-10-20
tags: [securite, ssrf, reseau]
---

# Un lien venu d'une donnée se contrôle sur l'adresse résolue, pas sur son texte

**Symptôme.** Un script relisait les pages d'offres d'emploi (liens venus
d'API ou d'ajouts manuels) pour savoir si elles étaient fermées. Il refusait
`localhost` et `127.…` dans le lien. La relecture de sécurité a fait passer
`http://localhost.:3000/` (point final) et un nom public qui résout vers
127.0.0.1 : l'application locale, sans authentification, écoutait là.

**Cause.** Le contrôle portait sur le **texte** du nom, alors que le danger
est l'**adresse** à laquelle on se connecte — qu'un nom, une redirection ou un
rebinding DNS peuvent changer après le contrôle.

**Règle.** Quand le code ouvre un lien qui vient d'une donnée : résoudre le
nom, refuser toute adresse privée, de bouclage ou réservée (IPv4 et IPv6,
`::ffff:` comprises), **se connecter à l'adresse vérifiée**, et refaire le
contrôle à **chaque** redirection (et refuser https → http). Un filtre de
texte n'est qu'un premier tamis.

**Seconde occurrence, autre forme (FIBDA CONNECT, 2026-11-28).** Un filtre anti-hameçonnage des messages WhatsApp (textes composés avec un prénom saisi par le public) refusait les liens par **liste de terminaisons** et par motif « domaine suivi d'un séparateur ». La revue l'a fait tourner : `fibda-paiement.com.` (point final), `evil.ru`, `app.fibda.ci.evil.ru`, `x@evil.com/pay` et un domaine en pleine largeur passaient. Règle : un texte destiné à un lien cliquable se filtre en **liste blanche** après normalisation NFKC — retirer l'hôte exact autorisé, puis refuser tout ce qui ressemble encore à un domaine ou à un schéma.

Voir [[le-client-n-est-jamais-une-autorite]], [[un-garde-fou-qui-compte-zero-par-invisibilite-n-est-pas-un-garde-fou]].
