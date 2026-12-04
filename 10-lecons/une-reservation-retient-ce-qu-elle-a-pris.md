---
titre: Une réservation retient ce qu'elle a pris, l'annulation rend exactement cela
type: lecon
origine: FIBDA CONNECT — 2026-12-04
tags: [donnees, concurrence, metier, billetterie]
---

# Une réservation retient ce qu'elle a pris, l'annulation rend exactement cela

**Symptôme.** Un pass de quatre jours vendu le deuxième jour de la compétition
était refusé « complet » alors que les jours 2 à 4 avaient de la place : le
jour 1, déjà passé, était plein. La vente décomptait une place sur **chaque
jour du produit**, jours passés compris. Trouvé par la QA en jouant le cas,
pas par les tests : celui de la billetterie attendait justement le décompte
des quatre jours.

**Cause.** Ce qu'une vente prend dépendait de l'instant de la vente, mais
rien ne le gardait : le décompte et l'annulation relisaient les jours **du
produit**. Une fois le calcul corrigé pour ne prendre que les jours à venir,
une annulation recalculée depuis le produit aurait rendu aussi le jour 1,
jamais pris : des places créées de rien.

**Règle.** Toute opération qui décompte un stock (places, quotas, lots,
caisse) **enregistre sur elle-même ce qu'elle a décompté**, figé, et
l'opération inverse rend **cette liste**, jamais un recalcul depuis l'état
courant du catalogue. Pour les lignes antérieures, la migration remplit la
colonne avec ce qui a réellement été pris à l'époque, pas avec la règle
nouvelle.

**Corollaire.** Le test du correctif part du monde (« vendu au jour 2, jour 1
plein : jours 2 à 4 décomptés, annulation rend 2 à 4 ») et se voit rouge
avant le code. Le test qui portait l'ancien décompte encodait le défaut :
voir [[un-test-qui-porte-la-formule-la-protege]].

Voir aussi [[un-acte-passe-se-juge-sur-des-faits-dates-jamais-sur-un-etat-courant]], [[une-mise-a-jour-atomique-porte-sa-condition-d-arret]].
