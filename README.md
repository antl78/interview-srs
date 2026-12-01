# interview-srs

Un entraîneur à répétition espacée pour les entretiens techniques (data / AI engineering). On s'exerce en SQL et en Python, on révise des mémocards, et l'app planifie ce qu'il faut revoir et quand.

![Capture d'écran de interview-srs](docs/screenshot.png)

**Application en ligne :** [mysqlapp.streamlit.app](https://mysqlapp.streamlit.app/)
*(L'app est privée : l'accès est possible sur demande.)*

## Pourquoi

Préparer un entretien technique, c'est retravailler les mêmes réflexes jusqu'à ce qu'ils soient automatiques : window functions, pièges du `GROUP BY`, générateurs, décorateurs... Les applis de mémocards couvrent le rappel, mais pas l'écriture d'une vraie requête ou d'une vraie fonction. interview-srs combine les deux : on soumet du code, l'app le compare au résultat attendu, et un calendrier de répétition espacée ramène les exercices ratés.

Elle est pensée pour le smartphone, car une grande partie de mes révisions se fait en déplacement.

## Fonctionnalités

- **61 exercices SQL** classés par thème et par niveau (joins, CTE, agrégations, `GROUPING SETS`, window functions, dates, CRUD...). La requête est exécutée dans DuckDB et son résultat est comparé à l'attendu : toute formulation valide est acceptée.
- **75 exercices Python** répartis en 20 thèmes (niveaux 1 à 4 pour l'instant : Python idiomatique, stdlib et data model, generators / closures / decorators). La fonction est exécutée sur des cas de test, dont des cas limites et des cas de performance qui rejettent les solutions naïves.
- **Mémocards** SQL et Python : fonctions clés, pièges classiques, exemples exécutables.
- **Répétition espacée** avec des intervalles de 2 / 7 / 21 jours, suivie par matière.
- **Interface adaptée au mobile** : verdict affiché avant le tableau, sidebar repliée automatiquement, bouton de validation dans l'éditeur.

## Stack technique

| Couche | Choix |
|---|---|
| Langage | Python 3.11+ |
| Interface | Streamlit (multipage, `st.navigation`) |
| Base de données | DuckDB (contenu des exercices et progression) |
| Éditeur de code | `streamlit-code-editor` |
| Tests | pytest (201 tests) |
| Dépendances | uv |
| Hébergement | Streamlit Community Cloud |

## Fonctionnement

- **Vérification SQL** (`sql_check.py`) : exécute la requête soumise et compare le résultat à celui de la solution de référence. Les exercices CRUD s'exécutent dans une transaction toujours annulée (`ROLLBACK`), puis l'état final de la table est comparé.
- **Vérification Python** : `python_check.py` lance le code de l'utilisateur dans un processus séparé, avec un délai maximal de 5 s ; dans ce processus, `python_runner.py` exécute les cas de test, capture les `print` et compare les résultats avec des règles strictes sur les types (`exact`, `unordered`, `approx`, exceptions attendues).
- **Progression** (`data/progress.duckdb`) : un fichier DuckDB local, indexé par `(track, exercise_name)`, séparé de la base de contenu versionnée.

## Structure du projet

```
app.py                  point d'entrée, navigation groupée par matière
init_db.py              construit la base de contenu (exercices SQL, tables, mémocards)
srs_core.py             logique commune : connexion DuckDB, planning 2/7/21, menu des thèmes, ergonomie mobile
sql_check.py            comparaison des résultats SQL et bac à sable CRUD
python_check.py         lancement du code utilisateur dans un processus séparé (délai de 5 s)
python_runner.py        exécution des cas de test et règles de comparaison
python_catalog.py       chargement des exercices Python depuis les fichiers
python_flashcard_catalog.py  chargement des mémocards Python
views/                  une page par mode et par matière
answers/                solutions de référence des exercices SQL
python_exercises/       un fichier .py par exercice, un dossier par thème
python_flashcards/      mémocards sous forme de fichiers exécutables
data/                   base de contenu (versionnée) et base de progression (ignorée par git)
tests/                  solutions de référence, runner, exemples des mémocards
```

Chaque solution de référence Python et chaque exemple de mémocard est exécuté par la suite de tests : le contenu ne peut pas dériver en silence par rapport à sa sortie attendue.

## Lancer en local

```bash
git clone https://github.com/antl78/interview-srs.git
cd interview-srs
uv sync
uv run streamlit run app.py
```

La base de contenu est déjà versionnée dans `data/`. Pour la reconstruire après une modification des exercices SQL :

```bash
uv run python init_db.py
```

Lancer les tests :

```bash
uv run pytest
```

## Feuille de route

- Plus de contenu niveau entretien (dates et pandas, algorithmes classiques, POO et typing)
- Nouveaux formats adaptés au mobile : QCM, « que va afficher ce code ? », « trouve le bug »
- Passage de la planification à intervalles fixes à FSRS

## Notes

- Les énoncés des exercices sont en français ; le code, les identifiants et les commits sont en anglais.
- Le code utilisateur est isolé dans un processus séparé, ce qui protège l'app des boucles infinies et des plantages, mais ce n'est pas un bac à sable durci. C'est pourquoi l'app reste privée.

## Auteur

Antoine, data engineer orienté IA (EFREI).
[GitHub](https://github.com/antl78)
