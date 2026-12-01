---
titre: En zsh, une variable nommée `path` écrase le PATH
type: lecon
origine: FIBDA CONNECT — 2026-12-01
tags: [shell, zsh, outillage]
---

# En zsh, une variable nommée `path` écrase le PATH

**Symptôme.** Juste après une mise en ligne, je vérifie une nouvelle route de l'API
avec une commande d'une ligne : `path=$(… | grep -o "'/[^']*'")`, puis
`curl … https://site$path`. Résultat : `command not found: curl`, trois fois, alors
que `curl` venait de marcher dans la commande précédente. Rien n'est mesuré, et le
réflexe est de croire que l'outil a disparu de la machine.

**Cause.** En zsh, la variable `path` en minuscules est un tableau **lié** à `PATH`.
`path=/v1/…` remplace donc tout le chemin de recherche des commandes par une seule
entrée bidon, jusqu'à la fin du shell. Bash n'a pas ce lien : la même ligne y marche.

**Règle.** Dans une commande ou un script lancé sous zsh, ne jamais appeler une
variable `path`, ni `cdpath`, `fpath`, `manpath`, `module_path` (tous liés à leur
majuscule), ni `status` (en lecture seule). Prendre un nom métier : `route`, `url`,
`fichier`.

**Corollaire.** Un `command not found` sur un outil qui marchait la ligne d'avant
vient de l'environnement de la commande, pas de la machine : regarder ce que la
ligne a affecté avant de chercher ailleurs.

Voir [[un-env-ne-se-source-pas-dans-le-shell]], [[mesurer-l-outil-avant-de-conclure]].
