# TP1 · MongoDB

## Partie 2 · Prise en main de MongoDB

Dans cette partie, on travaille sur le catalogue de films de la base documentaire `sample_mflix`.

### Base de travail

Le jeu de données est distribué sous forme d’archive BSON. Pour préparer la base locale, on récupère cette archive avec `curl`, puis on utilise `mongorestore`. Le paramètre `--nsInclude` limite la restauration aux collections de `sample_mflix`.

```sh
curl -L https://atlas-education.s3.amazonaws.com/sampledata.archive -o sampledata.archive
mongorestore --port 27017 --archive=sampledata.archive --nsInclude="sample_mflix.*"
```

Dans `mongosh`, on sélectionne la base avec `use`, puis on litte ses collections avec `show collections`. On travaille sur `movies`, qui contient un document par film. Pour examiner la structure d’un premier document, on demande uniquement son titre, son année et ses genres. La projection `_id: 0` masque son identifiant.

```javascript
use sample_mflix
show collections
db.movies.findOne({}, { _id: 0, title: 1, year: 1, genres: 1 })
```

### A. Sélectionner les films

Dans `find()`, le premier argument indique les films recherchés. Le deuxième, appelé **projection**, précise les champs à afficher. MongoDB conserve l’identifiant `_id` par défaut.

**1. Films sortis depuis 2015**

```javascript
db.movies.find({ year: { $gte: 2015 } }).limit(5)
```

Avec `$gte`, on inclut 2015 et les années suivantes. On limite l’affichage à cinq documents. En l’absence de tri explicite, ces cinq films peuvent apparaître dans un ordre quelconque.

**2. Comédies**

```javascript
db.movies.find({ genres: "Comedy" })
```

On cherche la valeur `Comedy` dans le tableau `genres`. Une comédie romantique satisfait aussi ce filtre, puisque le film peut appartenir à plusieurs genres.

**3. Films sortis entre 2000 et 2005**

```javascript
db.movies.find({ year: { $gte: 2000, $lte: 2005 } }, { title: 1, year: 1 }).pretty()
```

On combine deux bornes inclusives sur `year`. On conserve le titre et l’année pour pouvoir vérifier directement que chaque film appartient à la période demandée.

**4. Films à la fois dramatiques et romantiques**

```javascript
db.movies.find({ genres: { $all: ["Drama", "Romance"] } }, { title: 1, genres: 1 })
```

Avec `$all`, on exige la présence de `Drama` et de `Romance` dans le même tableau. On affiche les genres à côté du titre pour vérifier cette double condition.

**5. Films sans champ de classification**

```javascript
db.movies.find({ rated: { $exists: false } }, { title: 1 })
```

Avec `$exists: false`, on recherche les documents où le champ `rated` est absent. Un film dont le champ existe avec la valeur `null` est exclu.

### B. Résumer le catalogue

**6. Nombre de films par année**

```javascript
db.movies.aggregate([
  { $group: { _id: "$year", total: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
```

On regroupe les films par année avec `$group`. Chaque document ajoute 1 au compteur `total`. Dans le résultat, `_id` représente l’année et `total` le nombre de films de cette année. On trie ces lignes de la plus ancienne année à la plus récente.

**7. Note IMDb moyenne par genre**

```javascript
db.movies.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", moyenne: { $avg: "$imdb.rating" } } },
  { $sort: { moyenne: -1 } }
])
```

Avec `$unwind`, on crée une entrée par genre de chaque film. Un film classé en drame et en romance contribue donc aux deux moyennes. On calcule la moyenne des notes numériques avec `$avg`, puis on classe les genres par moyenne décroissante.

**8. Nombre de films par pays**

```javascript
db.movies.aggregate([
  { $unwind: "$countries" },
  { $group: { _id: "$countries", total: { $sum: 1 } } },
  { $sort: { total: -1 } }
])
```

On décompose le tableau `countries`, puis on compte les films associés à chaque pays. Une coproduction franco-italienne compte une fois pour la France et une fois pour l’Italie. Cela explique pourquoi la somme des totaux peut dépasser le nombre de films.

**9. Les cinq réalisateurs associés au plus de films**

```javascript
db.movies.aggregate([
  { $unwind: "$directors" },
  { $group: { _id: "$directors", total: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 5 }
])
```

On sépare les noms des coréalisateurs avant de compter les films de chacun. On trie les compteurs par ordre décroissant, puis on conserve cinq lignes. Ici, le classement mesure le nombre de films présents dans le catalogue.

**10. Classement des films selon leur note IMDb**

```javascript
db.movies.aggregate([
  { $sort: { "imdb.rating": -1 } },
  { $project: { title: 1, "imdb.rating": 1 } }
])
```

On trie les films selon le champ imbriqué `imdb.rating`. La valeur `-1` indique l’ordre décroissant. Avec `$project`, on garde le titre et la note pour lire le classement. Si certaines notes sont stockées sous forme de texte, on peut limiter le classement aux notes numériques avec `$match` et `$type: "number"` avant le tri.

### C. Modifier et vérifier les documents

Après une mise à jour, on lit deux compteurs dans la réponse de MongoDB. `matchedCount` indique combien de documents ont satisfait le filtre, et `modifiedCount` combien ont effectivement changé. Si la valeur demandée était déjà enregistrée, un document peut être trouvé sans être modifié.

**11. Ajouter un état au film Jaws**

```javascript
db.movies.updateOne({ title: "Jaws" }, { $set: { etat: "culte" } })
```

On cible un document intitulé *Jaws*. Avec `$set`, on ajoute le champ `etat` ou on remplace sa valeur. On relit ce champ avec `db.movies.findOne({ title: "Jaws" }, { _id: 0, title: 1, etat: 1 })`. La valeur recherchée est `"culte"`.

**12. Augmenter le nombre de votes pour Inception**

```javascript
db.movies.findOne({ title: "Inception" }, { _id: 0, "imdb.votes": 1 })
db.movies.updateOne({ title: "Inception" }, { $inc: { "imdb.votes": 100 } })
db.movies.findOne({ title: "Inception" }, { _id: 0, "imdb.votes": 1 })
```

On relève le nombre de votes avec la première lecture, puis on applique `$inc` une seule fois. On relit ensuite le nombre de votes pour vérifier que sa valeur a augmenté de 100. Relancer la mise à jour ajouterait encore 100 votes.

**13. Retirer les affiches**

```javascript
db.movies.updateMany({}, { $unset: { poster: "" } })
db.movies.countDocuments({ poster: { $exists: true } })
```

Avec le filtre vide `{}`, on parcourt tous les films. `$unset` enlève le champ `poster` des documents qui le possèdent. Après une mise à jour réussie, la requête de contrôle compte zéro document possédant encore ce champ.

**14. Renseigner le réalisateur de Titanic**

```javascript
db.movies.updateOne({ title: "Titanic", year: 1997 }, { $set: { directors: ["James Cameron"] } })
```

On remplace le tableau `directors` par un tableau contenant `"James Cameron"`. Le filtre du sujet utilise uniquement le titre. Pour cibler précisément le film de 1997 parmi des homonymes, on ajoute `year: 1997` au filtre de mise à jour.

### D. Construire des recherches plus précises

**15. Meilleure note par décennie**

```javascript
db.movies.aggregate([
  { $match: { year: { $type: "number" }, "imdb.rating": { $type: "number" } } },
  { $project: {
      decade: { $subtract: ["$year", { $mod: ["$year", 10] }] },
      "imdb.rating": 1
  } },
  { $group: { _id: "$decade", maxRating: { $max: "$imdb.rating" } } },
  { $sort: { _id: 1 } }
])
```

On sélectionne les années et les notes numériques. Pour rattacher une année à sa décennie, on lui soustrait le reste de sa division par 10. Par exemple, 1997 devient 1990. On regroupe les films par décennie et on conserve la meilleure note avec `$max`. Chaque ligne contient donc une décennie et une note maximale. Pour identifier aussi les films correspondants, il faudrait conserver leurs titres lors du regroupement.

**16. Titres qui commencent par « Star »**

```javascript
db.movies.find({ title: /^Star/ }, { title: 1 })
```

Dans l’expression `/^Star/`, le symbole `^` impose le début du titre. Un titre contenant « Star » uniquement au milieu est donc exclu.

**17. Films ayant plus de deux genres**

```javascript
db.movies.find({ $where: "this.genres.length > 2" }, { title: 1, genres: 1 })
```

Dans la requête du sujet, `this.genres.length` désigne le nombre de genres du film courant. Pour traiter aussi les documents sans tableau `genres`, on peut vérifier directement la présence de son troisième élément avec `db.movies.find({ "genres.2": { $exists: true } }, { title: 1, genres: 1 })`. Les indices commencent à zéro.

**18. Films réalisés par Christopher Nolan**

```javascript
db.movies.find({ directors: "Christopher Nolan" }, { title: 1, year: 1, "imdb.rating": 1 })
```

On cherche son nom dans le tableau `directors`, puis on conserve le titre, l’année et la note IMDb. Un film coréalisé est inclus si Christopher Nolan figure parmi les réalisateurs.

### E. Mesurer l’effet d’un index

**19. Créer un index sur l’année**

```javascript
db.movies.createIndex({ year: 1 })
```

On crée un index croissant sur `year` pour que MongoDB puisse localiser les films d’une année donnée sans parcourir toute la collection.

**20. Vérifier les index disponibles**

```javascript
db.movies.getIndexes()
```

On retrouve cet index dans la liste grâce à sa définition `key: { year: 1 }`. Cette lecture permet de vérifier sur quel champ porte l’index avant de comparer les recherches.

**21. Comparer les deux recherches pour 1995**

```javascript
db.movies.find({ year: 1995 }).hint({ $natural: 1 }).explain("executionStats")
db.movies.find({ year: 1995 }).hint({ year: 1 }).explain("executionStats")
```

On garde le même filtre dans les deux essais. Le premier `hint` impose un parcours de la collection, le second utilise l’index sur l’année. On compare d’abord `nReturned` : les deux essais doivent renvoyer le même nombre de films. On lit ensuite `totalDocsExamined` pour comparer le nombre de documents parcourus, puis `executionTimeMillis` pour comparer les durées. Sur une petite collection, deux durées proches peuvent masquer une différence importante dans le nombre de documents examinés.

**22. Supprimer l’index simple**

```javascript
db.movies.dropIndex({ year: 1 })
```

On retire l’index croissant sur l’année. Cette opération modifie les index de la collection et conserve les documents de films.

**23. Créer un index composé**

```javascript
db.movies.createIndex({ year: 1, "imdb.rating": -1 })
```

On place `year` en premier, en ordre croissant, puis `imdb.rating` en ordre décroissant. Cet ordre convient notamment à une recherche qui fixe une année et classe les films de cette année par note.

## Partie 3 · Questions sur la base de films

On travaille ici sur la base `lesfilms` et sa collection `films`.

### Importer et examiner les documents

L’outil `mongoimport` se lance dans le terminal, depuis un environnement qui a accès au fichier et au serveur MongoDB. L’option `--jsonArray` indique que le fichier contient un tableau de documents.

```sh
mongoimport --db lesfilms --collection films --file films.json --jsonArray
```

**1. Vérifier le nombre de films.** Dans `mongosh`, on sélectionne la base, puis on compte tous les documents de la collection.

```javascript
use lesfilms
db.films.countDocuments({})
```

Le fichier contient **278 films avec 278 identifiants distincts**. Après un import complet dans une collection initialement vide, le compteur attendu est donc **278**.

**2. Comprendre la structure d’un film.**

```javascript
db.films.findOne()
```

On lit un document entier. Par exemple, pour *La Guerre des étoiles*, le champ `_id` vaut `"movie:11"`, `year` vaut `1977` et `country` vaut `"US"`. Le réalisateur est décrit par le sous-document `director`, tandis que `actors` contient plusieurs sous-documents, un par acteur. Le tableau `grades` distingue la **note** numérique (`note`) du **grade** en lettres (`grade`). Sa première évaluation contient `{ note: 93, grade: "C" }`. Pour retrouver précisément cet exemple, on peut passer `{ _id: "movie:11" }` à `findOne()`.

### Filtrer les films et choisir les champs affichés

| N° | Commande dans mongosh | Résultat et interprétation |
|---|---|---|
| 3 | `db.films.find({ genre: "Action" })` | On obtient les documents des films d’action, dont *Kill Bill : Volume 1*, *Gladiator* et *Minority Report*. |
| 4 | `db.films.countDocuments({ genre: "Action" })` | En comptant les documents qui satisfont le même filtre, on obtient **36 films**. |
| 5 | `db.films.find({ genre: "Action", country: "FR" })` | En ajoutant le pays, on retrouve **3 films** : *L’Homme de Rio* (1964), *Nikita* (1990) et *Les tontons flingueurs* (1963). |
| 6 | `db.films.find({ genre: "Action", country: "FR", year: 1963 })` | Un seul document satisfait les trois conditions : **Les tontons flingueurs**. |
| 7 | `db.films.find({ genre: "Action", country: "FR" }, { grades: 0 })` | On retrouve les trois films français. Le deuxième argument exclut le tableau des évaluations de l’affichage. |
| 8 | `db.films.find({ genre: "Action", country: "FR" }, { _id: 0 })` | On masque uniquement l’identifiant du film. Si le sous-document `director` contient son propre `_id`, celui-ci reste visible. |
| 9 | `db.films.find({ genre: "Action", country: "FR" }, { _id: 0, title: 1, grades: 1 })` | On affiche le titre et le tableau complet des évaluations de chaque film. Par exemple, la première évaluation de *Nikita* est `{ note: 88, grade: "F" }`. |

### Comparer « au moins une note » et « toutes les notes »

**10. Films français d’action ayant au moins une note supérieure à 10.**

```javascript
db.films.find(
  { genre: "Action", country: "FR", "grades.note": { $gt: 10 } },
  { _id: 0, title: 1, "grades.note": 1 }
)
```

**Explication.** On sélectionne un film dès qu’une de ses notes dépasse 10. La projection renvoie ensuite toutes ses notes, ce qui explique le 4 de *L’Homme de Rio*.

**Résultat.** **3 films.**

| Titre | Notes renvoyées |
|---|---|
| L'Homme de Rio | 4, 30, 34, 28 |
| Nikita | 88, 36, 74, 62 |
| Les tontons flingueurs | 35, 48, 64, 42 |

**11. Films français d’action dont toutes les notes sont supérieures à 10.**

```javascript
db.films.find(
  {
    genre: "Action", country: "FR",
    "grades.0": { $exists: true },
    grades: { $not: { $elemMatch: { note: { $lte: 10 } } } }
  },
  { _id: 0, title: 1, "grades.note": 1 }
)
```

On exige au moins une évaluation, puis on exclut tout film qui possède une note inférieure ou égale à 10. On conserve **Nikita** et **Les tontons flingueurs**. *L’Homme de Rio* est éliminé à cause de son 4. Et si le seuil est de 40 dans cette question. Si on applique strictement « toutes les notes supérieures à 40 », aucun des trois films ne convient.

### Explorer les valeurs, les acteurs et les résumés

**12. Genres présents dans la collection.**

```javascript
db.films.distinct("genre")
```

**Explication.** On extrait les valeurs distinctes de `genre`. Deux libellés différents, par exemple « Drama » et « Drame », sont comptés séparément.

**Résultat.** **22 genres**, classés ici par ordre alphabétique.

```json
[
  "Action",
  "Adventure",
  "Aventure",
  "Comedy",
  "Comédie",
  "Crime",
  "Drama",
  "Drame",
  "Fantastique",
  "Fantasy",
  "Guerre",
  "Histoire",
  "Horreur",
  "Musique",
  "Mystery",
  "Mystère",
  "Romance",
  "Science Fiction",
  "Science-Fiction",
  "Thriller",
  "War",
  "Western"
]
```
#### 13. Lister les grades attribués

```javascript
db.films.distinct("grades.grade")
```

**Explication.** On parcourt le champ `grade` de toutes les évaluations et on garde une seule occurrence de chaque lettre.

**Résultat.** **6 grades** : `["A", "B", "C", "D", "E", "F"]`.

**14. Films dans lesquels joue au moins un des trois artistes indiqués.**

```javascript
db.films.find(
  { "actors._id": { $in: ["artist:4", "artist:18", "artist:11"] } },
  { _id: 0, title: 1 }
)
```

`$in` cherche l’un des trois identifiants dans la distribution. La requête renvoie **0 film** : dans ce fichier, les acteurs sont décrits par leur prénom, leur nom et leur année de naissance, sans champ `_id`. On peut vérifier cette limite avec `db.films.countDocuments({ "actors._id": { $exists: true } })`, qui donne également **0**. Pour identifier ces acteurs par leur nom, il faudrait disposer de la correspondance avec les identifiants de l’énoncé.

**Variante avec les champs disponibles.** Pour retrouver les trois artistes du sujet, il faudrait connaître les noms qui correspondent à leurs identifiants. On illustre la même recherche avec trois acteurs présents dans le fichier, Leonardo DiCaprio, Kate Winslet et Tom Hardy.

```javascript
db.films.find(
  { "actors.last_name": { $in: ["DiCaprio", "Winslet", "Hardy"] } },
  { _id: 0, title: 1 }
)
```

**Explication.** On remplace `actors._id` par `actors.last_name` et les trois identifiants par les trois noms de famille. On garde `$in` car un seul de ces noms dans la distribution suffit pour retenir le film. La projection affiche son titre. Ainsi, *Titanic* apparaît une seule fois, même si DiCaprio et Winslet y jouent tous les deux.

**Résultat pour ces trois acteurs.** On obtient **7 films**.

- Eternal Sunshine of the Spotless Mind
- Titanic
- Raison et Sentiments
- Inception
- The Dark Knight Rises
- Django Unchained
- The Revenant

**15. Films sans résumé.**

```javascript
db.films.find(
  { $or: [{ summary: "" }, { summary: null }] },
  { _id: 0, title: 1, summary: 1 }
)
```

**Explication.** On recherche un résumé vide, nul ou absent. Le document trouvé contient une chaîne vide.

**Résultat.** **1 film.**

```json
[
  {
    "title": "Star Wars, épisode IX",
    "summary": ""
  }
]
```

**16. Films de 1997 avec Leonardo DiCaprio.**

```javascript
db.films.find(
  { year: 1997, actors: { $elemMatch: { first_name: "Leonardo", last_name: "DiCaprio" } } },
  { _id: 0, title: 1, year: 1 }
)
```

**Explication.** On combine les deux critères. Avec `$elemMatch`, le prénom et le nom doivent appartenir au même acteur.

**Résultat.** **1 film.**

```json
[
  {
    "title": "Titanic",
    "year": 1997
  }
]
```

**17. Films de 1997 ou avec Leonardo DiCaprio.**

```javascript
db.films.find(
  { $or: [
      { year: 1997 },
      { actors: { $elemMatch: { first_name: "Leonardo", last_name: "DiCaprio" } } }
  ] },
  { _id: 0, title: 1, year: 1 }
)
```
**Explication.** Avec `$or`, satisfaire une seule condition suffit. *Titanic* satisfait les deux et apparaît une seule fois.

**Résultat.** **9 films.**

| Titre | Année |
|---|---:|
| Jackie Brown | 1997 |
| Le monde perdu : Jurassic Park | 1997 |
| Starship Troopers | 1997 |
| Titanic | 1997 |
| Volte/Face | 1997 |
| On connaît la chanson | 1997 |
| Inception | 2010 |
| Django Unchained | 2012 |
| The Revenant | 2015 |
