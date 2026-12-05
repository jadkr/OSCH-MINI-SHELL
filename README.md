# ocsh — Mini-shell en C

## Présentation

`ocsh` est un mini interpréteur de commandes écrit en C pour Linux. Le projet met en pratique la création et la gestion de processus, les communications par tubes (pipes), les redirections d'entrée/sortie et l'interprétation de commandes et de scripts.

Le dépôt remis contient le code source original du projet, les scripts de tests, les exemples et le Makefile. Les fichiers sources sont conservés dans `code/src/`.

## Contenu du dépôt

```text
.
├── code/
│   ├── src/          # sources C et en-tête commun ocsh.h
│   ├── tests/        # tests automatisés
│   ├── examples/     # script de démonstration et exemple ocshrc
│   └── Makefile      # compilation, tests et nettoyage
├── rapport.pdf       # rapport du projet
└── README.md         # ce fichier
```

## Prérequis

- Un système Linux ou un environnement compatible (par exemple WSL).
- GCC.
- GNU Make.

## Compilation

Depuis la racine du dépôt :

```sh
cd code
make
```

La compilation produit l'exécutable `code/ocsh`.

## Lancement

Mode interactif :

```sh
./ocsh
```

Exécuter une commande :

```sh
./ocsh -c 'say Bonjour -> wc -c'
```

Exécuter un script avec des arguments :

```sh
./ocsh examples/demo.ocsh Ali 4
```

## Tests

Depuis le dossier `code/` :

```sh
make test
```

Le script `tests/run_tests.sh` regroupe 36 vérifications fonctionnelles. Sur l'environnement de préparation, la compilation avec les options du Makefile et l'exécution de cette suite ont donné **36 tests réussis et 0 échec**. Le test interactif `tests/pty_test.py` est également fourni dans le dépôt ; il peut être lancé séparément avec Python 3.

## Commandes et opérateurs propres à ocsh

| Fonction | Syntaxe ocsh | Équivalent ou rôle |
|---|---|---|
| Changer de répertoire | `go dossier` | équivalent de `cd` |
| Quitter | `quit` | équivalent de `exit` |
| Afficher le répertoire | `path` | équivalent de `pwd` |
| Afficher du texte | `say texte` | équivalent de `echo` |
| Aide | `info` | aide intégrée |
| Historique | `past` | historique des commandes |
| Pipeline | `cmd1 -> cmd2` | transmet la sortie à la commande suivante |
| Arrière-plan | `commande &` | lance une tâche en arrière-plan |

Alias externes définis dans le code : `list` vers `ls`, `show` vers `cat`, `copy` vers `cp`, `move` vers `mv`, `del` vers `rm`, `newdir` vers `mkdir` et `newfile` vers `touch`.

Les redirections implémentées sont `<`, `>`, `>>` et `2>`. Le shell prend aussi en charge `;`, `&&`, `||`, les variables et expansions décrites dans le rapport, ainsi que les structures `if`, `for` et `while` du mode script.

## Organisation du code source

- `src/main.c` : point d'entrée, boucle interactive (REPL), mode `-c`, mode script et chargement de `~/.ocshrc`.
- `src/lexer.c` : analyse lexicale, guillemets, expansions et globbing.
- `src/exec.c` : construction et exécution des commandes, pipelines, redirections et opérateurs de séquencement.
- `src/builtins.c` : commandes internes et alias.
- `src/jobs.c` : signaux et contrôle des tâches en arrière-plan / premier plan.
- `src/script.c` : interprétation des structures de contrôle et lecture de scripts.
- `src/vars.c` : variables locales et exportées.
- `src/lineedit.c` : lecture de ligne interactive, historique et complétion.
- `src/ocsh.h` : structures communes, constantes et prototypes.

## Limites connues

Les limites documentées dans le code d'origine sont : absence de fonctions shell, de `case`, de `break` et `continue`, et de here-documents (`<<`). La redirection combinée `2>&1` n'est pas prise en charge. L'édition de ligne travaille en octets, ce qui peut décaler le curseur avec certains caractères accentués.

## Démonstration

Un scénario de commandes est décrit dans `code/DEMO.md` dans l'archive de travail d'origine ; pour cette remise, le script exécutable fourni est `code/examples/demo.ocsh`. La vidéo `demo.mp4` n'est pas incluse, conformément à l'indication qu'elle n'est pas obligatoire.
