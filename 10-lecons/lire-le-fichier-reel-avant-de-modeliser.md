---
titre: Lire le fichier réel avant de modéliser
type: lecon
origine: Synoé — 2026-08-22
tags: [donnees, import, produit]
---

# Lire le fichier réel avant de modéliser

**Symptôme.** Le fichier de l'utilisatrice **ressemblait** à une liste de
personnes. C'était en réalité un registre d'événements où chaque ligne est une
copie de la précédente, augmentée. Le modèle « une ligne = une fiche » qu'on en
avait déduit créait **un doublon par événement**.

**Cause.** La structure avait été lue dans les **en-têtes de colonnes**, pas dans
les données.

**Règle.** Avant de décider d'une forme de données à partir d'un export :
**regrouper les lignes et chercher ce qui se répète**. La structure est dans les
répétitions, pas dans les en-têtes.

**Et d'abord l'obtenir.** Exiger le fichier réel avant d'écrire le modèle :
pas une description, pas une capture. Sur Synoé, deux ADR entiers ont dû être
réécrits quand il a enfin été ouvert. S'il manque, c'est le premier point
bloquant du projet → [[recueillir-les-retours-de-l-utilisateur-reel]].

**Plus généralement.** Un export produit par un humain porte sa manière de
travailler. Le modéliser sans l'avoir regardé, c'est modéliser sa propre
supposition.

**Seconde occurrence — FIBDA CONNECT, 2026-12-04.** L'import des résultats
strongman reposait sur un contrat de classeur **supposé**. Lu dans le code de
l'application, le vrai bouton d'export produisait un `.xls` que l'API lisait
**sans aucun point**, que l'écran refusait par son extension, et l'API acceptait
et stockait le classeur complet, avec téléphones et contacts d'urgence. Côté
bodybuilding, l'exemple avait été tiré de la version Python, qui sert de
secours : la version en service était un port TypeScript (identique à l'octet,
par chance). Règle complétée : le fichier réel est celui que produit **la
version en service** ; quand son code est accessible, l'exemple de test se
génère **par ce code**, sur données fictives, hors de son dépôt.

Voir aussi [[le-calcul-sort-de-l-ecran]], [[normaliser-a-la-lecture]].
