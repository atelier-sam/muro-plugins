# Les plugins de Muro

Les plugins que tu peux ajouter à [Muro](https://github.com/atelier-sam/muro) depuis l'app. Chacun a son fichier dans [`plugins/`](plugins) : son auteur, son code, le commit exact et les contrôles qu'il a passés. Les versions retirées sont dans [`retraits.toml`](retraits.toml), avec la raison.

[Read in English](README.md)

## Proposer un plugin

Il faut un compte GitHub et un dépôt public. C'est gratuit.

1. Écris un plugin `wasm` et remplis `publication.toml` : [le guide](https://github.com/atelier-sam/muro/blob/main/docs/plugins.md) montre comment.
2. Lance `muro-plugin catalogue verifier .` : il relit ta fiche comme le robot. Le robot juge ensuite ton dépôt et construit ton code.
3. Pose l'étiquette de la version dans ton dépôt, par exemple `v1.0.0`.
4. [Remplis le formulaire](../../issues/new?template=plugin.yml) : l'adresse de ton dépôt, et la version. C'est tout.

Le robot répond sur ta demande. Tu peux avoir une seule demande ouverte à la fois, et la modifier relance les contrôles. Il passe dix fois au plus par compte en 24 heures. Ne joins pas de module : celui que les gens reçoivent est construit par le robot, depuis ton code.

## Les règles

Un refus donne le numéro de la règle, ou l'étape à refaire quand c'est le formulaire, la fiche ou la taille qui ne va pas.

1. **Le code est public**, avec une licence qui permet à chacun de le construire et de partager le résultat. MIT et Apache-2.0 conviennent.
2. **Il se construit deux fois pareil.** Deux machines neuves construisent ton plugin au commit de l'étiquette, avec ton `Cargo.lock`. Les deux modules doivent être identiques, à l'octet près. Ton dépôt a un seul `Cargo.lock`, et aucun `.gitattributes` qui change le code à la récupération : le code récupéré est, à l'octet près, celui de ton commit.
3. **Ton paquet ne lance rien pendant la construction.** Ton paquet n'a pas de `build.rs`. Ceux de tes dépendances, et leurs macros, tournent sur la machine de GitHub pendant la construction. Ton dépôt n'a ni dossier `.cargo`, ni fichier `rust-toolchain`. Les dépendances viennent de crates.io, pas d'une adresse ni d'un dossier. Une seule exception : le kit de Muro, à l'étiquette que `init` a écrite.
4. **Aucune faille connue** dans les dépendances.
5. **Il ne demande que ce qu'il montre.** Chaque site, jeton ou commande a une utilité visible sur la carte.
6. **Il fait ce qu'il dit.** Pas de publicité, pas de suivi, aucun envoi que la personne n'attendrait pas.
7. **Son nom ne se confond avec aucun autre**, et ne laisse pas croire qu'il vient d'une marque.
8. **L'exemple est inventé.** Tout le monde voit `exemple.json` : n'y mets jamais tes propres données.

## Après le robot

- **La première version envoyée par quelqu'un d'autre est lue par une personne.** De même pour toute version qui change ce que le plugin peut faire, son auteur, son dépôt, son nom ou ses réglages. Je ne promets pas de délai.
- **Toute autre mise à jour** paraît 48 heures après les contrôles. Si on a volé ton compte, ça te laisse le temps de le dire.

## Si tu n'es pas d'accord, ou si tu veux partir

- **Un refus te semble faux :** réponds sur ta demande. Une personne la lit.
- **Tu veux retirer ton plugin :** ouvre une demande depuis le compte qui l'a proposé. Il quitte la bibliothèque, et reste chez ceux qui l'ont déjà installé.
- **Un plugin fait ce qu'il ne devrait pas :** [signale-le en privé](../../security/advisories/new). Une version dangereuse est retirée, et l'app l'arrête sur chaque Mac qui l'a installée d'ici.

## Ce que ces contrôles ne prouvent pas

Le robot fait tourner le code de l'auteur sur une machine jetable, sans aucun secret. Son rapport peut quand même être faux, puisque ce code a tourné à côté de lui. Ce qui compte pour publier est contrôlé une seconde fois, ailleurs, à partir du module lui-même, sans relancer la construction.

Deux constructions identiques montrent que le module vient de ce code et de ces dépendances-là, rien de plus. Une dépendance peut changer ce qui est construit sans que le code du plugin le montre. La lecture porte sur la première version, pas sur chaque dépendance ni sur chaque mise à jour.

Ce qui te protège, c'est la boîte. Un plugin accepté y reste : il ne lit pas tes fichiers et ne joint que les sites qu'il annonce ou que tu saisis. Il peut quand même afficher une information fausse, ou envoyer à ces sites ce que tu y as saisi. C'est pourquoi l'app te les montre et demande ton accord.
