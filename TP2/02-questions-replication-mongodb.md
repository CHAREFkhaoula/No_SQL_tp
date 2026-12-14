# TP2 · Réplication et tolérance aux pannes avec MongoDB

## Partie 2 · Questions

On étudie les rôles des membres d’un *replica set*, sa configuration et son comportement en cas de panne. La numérotation reprend celle du sujet, qui passe de la question 35 à la question 37.

### Compréhension de base

#### 1. Qu’est-ce qu’un Replica Set dans MongoDB ?

Un *replica set* est un groupe d’instances MongoDB qui travaillent ensemble pour conserver plusieurs copies d’un même jeu de données. Par exemple, on peut répartir la collection `films` sur trois serveurs en donnant à chacun une copie complète. Si le primaire tombe en panne, les deux autres peuvent élire un nouveau primaire et permettre la reprise des écritures.

#### 2. Quel est le rôle du Primary dans un Replica Set ?

Le primaire reçoit les écritures de l’application. Quand on modifie le titre d’un film, il applique la modification et l’inscrit dans un journal appelé *oplog*. Les secondaires utilisent ce journal pour reproduire la modification. Par défaut, le primaire répond aussi aux lectures.

#### 3. Quel est le rôle essentiel des Secondaries ?

Chaque secondaire maintient une copie des données en appliquant les opérations du journal de réplication. Cette copie peut avoir un léger retard. Si le primaire devient indisponible, un secondaire éligible peut prendre le relais après avoir obtenu la majorité des voix.

#### 4. Pourquoi MongoDB n’autorise-t-il pas les écritures sur un Secondary ?

On fait passer les écritures des clients par le primaire pour leur donner un ordre commun. Si deux serveurs acceptaient indépendamment deux titres différents pour le même film, leurs copies pourraient diverger. Le secondaire met donc ses données à jour en appliquant les opérations déjà ordonnées par le primaire.

#### 5. Qu’est-ce que la cohérence forte dans le contexte MongoDB ?

Pour un document donné, on veut qu’une lecture commencée après la confirmation d’une écriture retrouve cette modification ou une modification plus récente. Par exemple, après confirmation d’une correction du titre d’un film, une nouvelle lecture doit afficher le titre corrigé si personne ne l’a modifié depuis. Dans MongoDB, pour une lecture ciblant un document unique par son identifiant, on obtient cette garantie en lisant sur le primaire avec `readConcern: "linearizable"` et en validant les écritures avec `writeConcern: { w: "majority" }`.

#### 6. Quelle est la différence entre `readPreference` : "primary" et "secondary" ?

La préférence de lecture indique au client **où envoyer la requête**.

| Préférence | Membre interrogé | Conséquence |
|---|---|---|
| `primary` (par défaut) | Le primaire uniquement | Pendant une élection, la lecture doit attendre qu’un primaire soit disponible et peut échouer si le délai d’attente expire. |
| `secondary` | Un secondaire éligible uniquement | On peut lire une ancienne valeur si la dernière modification est encore en cours de réplication. |

#### 7. Dans quel cas pourrait-on souhaiter lire sur un Secondary malgré les risques ?

On peut utiliser un secondaire pour un tableau de bord qui compte les films par genre toutes les heures. Si un film ajouté à l’instant apparaît lors de l’actualisation suivante, le rapport reste utile. On réserve ainsi une partie de la capacité du primaire aux opérations qui en ont besoin.

**Documentation MongoDB** · [Réplication](https://www.mongodb.com/docs/manual/replication/) · [Préférences de lecture](https://www.mongodb.com/docs/manual/core/read-preference/) · [Lecture linéarisable](https://www.mongodb.com/docs/manual/reference/read-concern-linearizable/).

### Commandes et configuration

#### 8. Quelle commande permet d’initialiser un Replica Set ?

On exécute `rs.initiate()` **une seule fois**, dans `mongosh` connecté au premier serveur. Dans cet exemple, les processus `mongod` ont démarré avec le nom de réplica set `rs0`. Les noms d’hôtes sont des exemples à adapter aux adresses que les membres peuvent utiliser pour communiquer entre eux.

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" }
  ]
})
```

Le premier `_id` nomme le groupe. Dans `members`, chaque `_id` identifie un serveur et `host` donne son adresse. MongoDB installe cette configuration puis les membres élisent un primaire. On vérifie le résultat avec `rs.status()` avant de poursuivre.

#### 9. Comment ajouter un nœud à un Replica Set après son initialisation ?

On démarre la nouvelle instance avec le même nom de réplica set, puis on se connecte au **primaire** et on exécute la commande suivante.

```javascript
rs.add("mongo3:27017")
```

On ajoute ainsi le troisième serveur à la configuration. Il effectue sa synchronisation initiale, puis passe à l’état `SECONDARY` une fois prêt. On peut suivre cette progression avec `rs.status()`.

#### 10. Quelle commande permet d’afficher l’état actuel du Replica Set ?

Depuis un membre du groupe, on exécute :

```javascript
rs.status()
```

La commande décrit l’état du groupe vu par ce membre. Dans le tableau `members`, on lit `name` pour identifier le serveur, `stateStr` pour connaître son rôle ou son état de synchronisation, et `health` pour vérifier s’il est joignable (`1`) ou injoignable (`0`) depuis ce membre.

#### 11. Comment identifier le rôle actuel (Primary / Secondary / Arbitre) d’un nœud ?

On se connecte directement au nœud à examiner et on l’interroge avec :

```javascript
db.hello()
```

| Champ observé | Rôle du nœud interrogé |
|---|---|
| `isWritablePrimary: true` | Primaire. Il accepte les écritures de l’application. |
| `secondary: true` | Secondaire. Il réplique les données. |
| `arbiterOnly: true` | Arbitre. Il participe aux votes et ne stocke aucune copie des données. |

Le champ `primary`, lorsqu’il est présent, donne l’adresse du primaire connu. Il peut donc désigner un autre serveur que celui auquel on est connecté.

#### 12. Quelle commande permet de forcer le basculement du Primary ?

Sur le **primaire actuel**, on demande une bascule manuelle :

```javascript
rs.stepDown(60)
```

MongoDB vérifie qu’un secondaire éligible est suffisamment à jour pour prendre le relais. Si cette condition est remplie, le primaire cède son rôle et une élection peut avoir lieu. Les `60` secondes indiquent la durée pendant laquelle l’ancien primaire doit rester secondaire. Les écritures peuvent reprendre dès qu’un nouveau primaire est élu. On repère son adresse dans `rs.status()`.

#### 13. Comment peut-on désigner un nœud comme Arbitre ? Pourquoi le faire ?

Dans le scénario du sujet, on dispose de deux membres qui stockent les données. Pour ajouter un troisième membre comme arbitre, on démarre une instance dédiée avec le même nom de réplica set, puis on exécute sur le **primaire** :

```javascript
rs.addArb("arbitre:27017")
```

L’arbitre apporte une voix à l’élection sans conserver de données. Si le primaire tombe en panne, le secondaire éligible et l’arbitre peuvent encore réunir **deux voix sur trois**. Dans `rs.status()`, l’état attendu du nouveau membre est `ARBITER`.

À partir de MongoDB 5.0, l’ajout d’un arbitre à deux membres de données peut modifier la règle implicite de confirmation des écritures. Dans ce cas, on doit d’abord fixer explicitement la règle du groupe. Pour conserver une confirmation à la majorité, on utilise `db.adminCommand({ setDefaultRWConcern: 1, defaultWriteConcern: { w: "majority" } })`.

#### 14. Donnez la commande pour configurer un nœud secondaire avec un délai de réplication ( `slaveDelay` ).

On prend un groupe qui possède déjà un secondaire dédié nommé `mongo-retarde:27017`. On souhaite que sa copie reflète les données avec **120 secondes de retard**. Depuis le primaire, on modifie la configuration de ce membre :

```javascript
const cfg = rs.conf()
const membre = cfg.members.find(m => m.host === "mongo-retarde:27017")
membre.priority = 0
membre.hidden = true
membre.votes = 0
membre.secondaryDelaySecs = 120
rs.reconfig(cfg)
```

- `rs.conf()` charge la configuration actuelle du groupe.
- `find(...)` sélectionne le membre par son adresse. On reprend exactement le nom affiché dans `rs.conf().members`.
- `priority = 0` empêche ce membre retardé de devenir primaire.
- `hidden = true` le masque aux applications qui découvrent automatiquement les membres.
- `votes = 0` le rend non votant. On évite ainsi que la confirmation d’une écriture à la majorité dépende de cette copie volontairement en retard.
- `secondaryDelaySecs = 120` retarde l’application des opérations d’au moins deux minutes. Le sujet utilise l’ancien nom `slaveDelay`. À partir de MongoDB 5.0, on utilise `secondaryDelaySecs`.
- `rs.reconfig(cfg)` applique la configuration modifiée. On relit `rs.conf()` pour vérifier que le membre choisi porte bien la valeur `120`.

**Documentation MongoDB** · [Initialisation du groupe](https://www.mongodb.com/docs/manual/reference/method/rs.initiate/) · [Bascule manuelle](https://www.mongodb.com/docs/manual/reference/method/rs.stepDown/) · [Ajout d’un arbitre](https://www.mongodb.com/docs/manual/reference/method/rs.addArb/) · [Configuration d’un secondaire retardé](https://www.mongodb.com/docs/manual/tutorial/configure-a-delayed-replica-set-member/).

### Résilience et tolérance aux pannes

#### 15. Que se passe-t-il si le Primary tombe en panne et qu’il n’y a pas de majorité ?

On prend un groupe de trois membres votants, A, B et C. Si le primaire A tombe en panne et que B ne peut plus joindre C, B ne dispose que de sa propre voix. Il en faut deux pour élire un primaire. **Les écritures restent donc indisponibles** jusqu’à ce qu’une majorité puisse élire un membre éligible. Si B reste secondaire et que le client autorise les lectures sur un secondaire, on peut encore y consulter les données déjà répliquées.

#### 16. Comment MongoDB choisit-il un nouveau Primary ? Quels critères utilise-t-il ?

On distingue trois critères :

- **L’éligibilité.** Le candidat doit être un secondaire votant autorisé à devenir primaire. Un arbitre ou un membre configuré avec `priority: 0` ne peut pas se présenter.
- **L’avancement de la réplication.** MongoDB tient compte de la dernière opération répliquée. Un candidat en retard par rapport aux membres qu’il voit doit rattraper ce retard.
- **La priorité et les voix.** Une priorité plus élevée favorise un candidat. Pour être élu, il doit tout de même obtenir plus de la moitié des voix des membres votants configurés.

#### 17. Qu’est-ce qu’une élection dans MongoDB ?

Une **élection** est le vote par lequel les membres du groupe désignent un primaire. Par exemple, si B et C cessent de recevoir les signaux périodiques de A pendant le délai prévu, B peut se porter candidat. Si B reçoit sa propre voix et celle de C, il réunit deux voix sur trois et devient primaire. Les applications peuvent alors lui envoyer leurs écritures.

#### 18. Que signifie auto-dégradation du Replica Set ? Dans quel cas cela survient-il ?

Dans ce contexte, l’« auto-dégradation » désigne le **passage automatique du primaire au rôle de secondaire**. Par exemple, A fonctionne toujours, mais une coupure réseau l’isole de B et de C. Dès que A détecte qu’il ne peut plus communiquer avec une majorité de votants, il abandonne son rôle et cesse d’accepter les écritures. Cette décision se prend automatiquement, même si B et C n’ont pas encore élu de remplaçant.

#### 19. Pourquoi est-il conseillé d’avoir un nombre impair de nœuds dans un Replica Set ?

Ce qui compte est le nombre de **membres votants**. On a besoin de plus de la moitié de leurs voix pour élire un primaire. En supposant que les membres restants communiquent entre eux et qu’un candidat est éligible, on obtient les seuils suivants.

| Membres votants configurés | Voix nécessaires | Pannes de votants tolérées pour élire un primaire |
|---:|---:|---:|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

Passer de trois à quatre votants coûte un serveur supplémentaire sans permettre de supporter une deuxième panne. Avec cinq votants, les trois membres restants peuvent encore former une majorité après deux pannes.

#### 20. Quelles conséquences a une partition réseau sur le fonctionnement du cluster ?

Une **partition réseau** se produit quand des serveurs continuent de fonctionner mais ne peuvent plus communiquer entre certains groupes. On suppose que A est primaire et que B et C sont des secondaires éligibles, tous trois votants.

| Situation après la coupure | Ce qu’on observe |
|---|---|
| A reste en contact avec B. Seul C est isolé. | A conserve une majorité avec B et peut rester primaire. La copie de C prend du retard tant que C est isolé. |
| A est isolé. B et C restent en contact. | A se rétrograde lorsqu’il détecte la perte de majorité. B et C disposent de deux voix et peuvent élire un nouveau primaire. |
| A, B et C sont isolés les uns des autres. | Aucun membre ne réunit deux voix. Après détection de la coupure, le groupe reste sans primaire et les écritures sont suspendues. |

Quand la communication reprend, les secondaires se resynchronisent avec le primaire. Si l’ancien primaire avait accepté des écritures qui n’avaient pas été répliquées sur la majorité avant la coupure, celles-ci peuvent être annulées lors de son retour.

**Documentation MongoDB** · [Élections et partitions réseau](https://www.mongodb.com/docs/manual/core/replica-set-elections/) · [Nombre de membres votants et tolérance aux pannes](https://www.mongodb.com/docs/manual/core/replica-set-architectures/).

### Scénarios pratiques

#### 21. Vous avez 3 nœuds : 27017 (Primary) , 27018 (Secondary) , et 27019 (Arbitre) . Que se passe-t-il si le Primary devient injoignable ?

Si le secondaire sur le port `27018` est à jour, éligible et toujours en contact avec l’arbitre sur `27019`, il peut réunir **deux voix sur trois** et devenir primaire. Pendant l’élection, les écritures sont momentanément suspendues.

Après l’élection, on distingue deux situations. Une écriture demandant `w: 1` peut être confirmée par le nouveau primaire seul. Une écriture demandant `w: 2` ou `w: "majority"` dans ce groupe doit attendre un deuxième membre qui stocke les données. L’arbitre vote, mais il ne conserve aucune copie du document et ne peut donc pas confirmer son écriture.

#### 22. Vous avez configuré un Secondary avec un `slaveDelay` de 120 secondes. Quelle est son utilité ? Quels usages peut-on en faire dans la vraie vie ?

Le secondaire applique chaque opération avec au moins **120 secondes de retard**. Par exemple, si on supprime une collection par erreur à 14 h 00, sa copie peut encore être intacte à 14 h 01. Si on détecte l’erreur à temps, on peut isoler le membre retardé avant qu’il applique la suppression et utiliser sa copie pour récupérer la collection. Une fois la suppression appliquée, cette fenêtre est passée. On conserve donc aussi des sauvegardes indépendantes pour les erreurs découvertes plus tard.

#### 23. Un client exige une lecture toujours à jour, même en cas de bascule. Quelles options de `readConcern` et `writeConcern` recommanderiez-vous ?

Pour lire **un document identifié de manière unique**, par exemple un film sélectionné par son `_id`, on combine trois réglages :

| Réglage | Valeur | Rôle |
|---|---|---|
| `writeConcern` sur les écritures | `{ w: "majority" }` | On attend la confirmation de la majorité requise avant d’annoncer le succès de l’écriture. |
| `readPreference` sur les lectures | `"primary"` | On adresse la lecture au primaire. |
| `readConcern` sur les lectures | `{ level: "linearizable" }` | Une lecture réussie tient compte des écritures confirmées à la majorité avant son début. |

Pendant une bascule, la lecture peut attendre ou échouer. On peut fixer une limite avec `maxTimeMS` et réessayer après l’élection. C’est le résultat d’une **lecture réussie** qui bénéficie de la garantie de fraîcheur.

#### 24. Dans une application critique, vous voulez garantir que l’écriture est confirmée par au moins deux nœuds. Quelle option de `writeConcern` devez-vous utiliser ?

On utilise **`writeConcern: { w: 2 }`**. Le primaire compte comme première confirmation et un autre membre qui stocke les données doit également confirmer. Exemple dans la collection de test :

```javascript
db.films.insertOne(
  { _id: "tp2:film-demo", title: "Film de démonstration" },
  { writeConcern: { w: 2, wtimeout: 5000 } }
)
```

Le premier argument est le film à insérer. Le second fixe le nombre de confirmations et limite à 5 000 ms l’attente de réplication. Si cette attente expire, le client reçoit une erreur de confirmation. Le film peut déjà exister sur le primaire : on vérifie son identifiant avant de relancer l’insertion.

#### 25. Un étudiant a lu depuis un Secondary et récupéré une donnée obsolète. Expliquez pourquoi et comment éviter cela.

Supposons qu’on corrige le titre d’un film sur le primaire. Si l’étudiant interroge un secondaire avant que celui-ci ait appliqué la correction, il lit encore l’ancien titre. Cela s’explique par la réplication asynchrone. Pour éviter ce décalage, on dirige la lecture vers le primaire avec `readPreference: "primary"`. Si on exige aussi la garantie de fraîcheur pendant une bascule, on applique les réglages de la question 23.

#### 26. Montrez la commande pour vérifier quel nœud est actuellement Primary dans votre Replica Set.

Dans `mongosh`, on demande à un membre du groupe l’adresse du primaire qu’il connaît :

```javascript
db.hello().primary
```

Une réponse telle que `"mongo2:27017"` désigne le serveur élu. Pour savoir si **le serveur auquel on est connecté** est lui-même primaire, on lit `db.hello().isWritablePrimary`. Pendant une élection, l’adresse du primaire peut être momentanément absente.

#### 27. Expliquez comment forcer une bascule manuelle du Primary sans interruption majeure.

1. On vérifie avec `rs.status()` qu’un secondaire éligible est disponible, puis avec `rs.printSecondaryReplicationInfo()` qu’il a rattrapé le primaire. L’application doit être connectée au réplica set pour pouvoir découvrir le nouveau primaire.
2. Sur le primaire, on exécute `rs.stepDown(60)`. Il cède son rôle si un secondaire éligible est suffisamment à jour. Le paramètre empêche l’ancien primaire de reprendre son rôle pendant 60 secondes.
3. On vérifie le changement avec `db.hello().primary`. Les écritures peuvent reprendre dès l’élection du nouveau primaire. Le client peut réessayer les opérations compatibles après cette courte interruption.

#### 28. Décrivez la procédure pour ajouter un nouveau nœud secondaire dans un Replica Set en fonctionnement.

1. On démarre une nouvelle instance `mongod` avec son propre répertoire de données vide, le même `replSetName` que le groupe et une adresse joignable par les autres membres. Dans cet exemple, son adresse est `mongo4:27017`.
2. Depuis le primaire, on exécute `rs.add("mongo4:27017")`. Le nouveau membre reçoit la configuration et synchronise sa copie des données.
3. On suit `mongo4:27017` dans `rs.status().members`. L’état `SECONDARY` indique que la synchronisation initiale est terminée. On peut alors contrôler son retard avec `rs.printSecondaryReplicationInfo()`.

#### 29. Quelle commande permet de retirer un nœud défectueux d’un Replica Set ?

Depuis le primaire du groupe encore opérationnel, on utilise l’adresse exacte du membre figurant dans `rs.conf().members`. Pour retirer définitivement le membre de l’exemple précédent :

```javascript
rs.remove("mongo4:27017")
```

Cette commande retire le serveur de la configuration du groupe. On vérifie ensuite dans `rs.conf().members` que son adresse a disparu. Pour une panne temporaire, un membre peut normalement rejoindre le groupe à son retour sans avoir à le retirer puis à le réajouter.

#### 30. Comment configurer un nœud secondaire pour qu’il soit caché (non visible aux clients) ? Pourquoi ferait-on cela ?

Dans cet exemple indépendant, `mongo3:27017` est un secondaire qu’on souhaite réserver aux sauvegardes. Depuis le primaire, on exécute :

```javascript
const cfgCache = rs.conf()
const copie = cfgCache.members.find(m => m.host === "mongo3:27017")
copie.priority = 0
copie.hidden = true
rs.reconfig(cfgCache)
```

On charge la configuration, puis on retrouve le membre par son adresse. La priorité `0` le rend inéligible au rôle de primaire. Le réglage `hidden: true` le retire de la découverte automatique par les clients. La dernière ligne applique les modifications. Le membre continue de répliquer les données et reste accessible par connexion directe pour les opérations prévues, par exemple une sauvegarde.

#### 31. Montrez comment modifier la priorité d’un nœud afin qu’il devienne le Primary préféré.

On suppose que `mongo2:27017` est un membre votant, visible et éligible, et que les autres candidats ont une priorité de `1`. Depuis le primaire, on exécute :

```javascript
const cfgPriorite = rs.conf()
const prefere = cfgPriorite.members.find(m => m.host === "mongo2:27017")
prefere.priority = 2
rs.reconfig(cfgPriorite)
```

On récupère la configuration actuelle, on sélectionne le serveur et on porte sa priorité à `2`. MongoDB favorise alors sa candidature. Pour devenir primaire, ce membre doit toujours être suffisamment à jour et obtenir la majorité des voix. On contrôle la priorité avec `rs.conf()` et le rôle obtenu avec `rs.status()`.

#### 32. Expliquez comment vérifier le délai de réplication d’un Secondary par rapport au Primary.

Sur le primaire, on exécute :

```javascript
rs.printSecondaryReplicationInfo()
```

Pour chaque secondaire, on relève l’instant de la dernière opération appliquée et son écart avec le primaire. Si la dernière opération du primaire date de 14 h 00 min 10 s et celle du secondaire de 14 h 00 min 07 s, on observe **3 secondes de retard**. Il s’agit d’un écart entre les opérations répliquées. On répète la mesure pendant des écritures pour voir si le secondaire rattrape le primaire ou prend davantage de retard.

#### 33. Que fait la commande `rs.freeze()` et dans quel scénario est-elle utile ?

On se connecte directement au **secondaire concerné** et on exécute `rs.freeze(120)`. Pendant deux minutes, ce membre ne peut pas devenir primaire et continue de répliquer les données. C’est utile avant une maintenance sur ce serveur si une élection risque d’avoir lieu dans l’intervalle. On peut lever l’interdiction plus tôt avec `rs.freeze(0)`. Un autre candidat éligible doit rester disponible si on veut conserver la possibilité d’une bascule.

#### 34. Comment redémarrer un Replica Set sans perdre la configuration ?

Pour un redémarrage planifié, on procède **un membre à la fois**. La configuration du réplica set est conservée dans la base interne `local` de chaque membre, sur son volume de données.

1. On redémarre proprement un secondaire en réutilisant son volume (`dbPath`), son nom de réplica set et son adresse. Avec Docker, on rattache le volume de données existant au conteneur.
2. On attend son retour à l’état `SECONDARY` et son rattrapage avant de passer au membre suivant.
3. Pour redémarrer le primaire, on provoque d’abord une bascule comme à la question 27. Après l’élection, on redémarre l’ancien primaire, puis on vérifie l’état de tous les membres avec `rs.status()`.

Le groupe retrouve sa configuration au démarrage. La commande `rs.initiate()` sert uniquement à sa création initiale.

#### 35. Expliquez comment surveiller en temps réel la réplication via les logs MongoDB ou commandes shell.

On peut suivre deux informations complémentaires pendant une manipulation :

- **Le retard et les rôles.** Dans `mongosh`, on répète `rs.printSecondaryReplicationInfo()` pour comparer les délais et `rs.status()` pour repérer les changements de rôle.
- **Les événements au moment où ils surviennent.** Si le conteneur MongoDB s’appelle `mongo2` et écrit ses journaux dans la sortie du conteneur, on ouvre un deuxième terminal et on exécute :

```shell
docker logs --since 1m --follow mongo2
```

`--since 1m` affiche la dernière minute et `--follow` laisse le terminal à l’écoute. On peut ainsi relever l’heure d’une élection ou d’un changement d’état, puis la comparer au rôle annoncé par `rs.status()`. **Ctrl+C** quitte le suivi des journaux.

**Documentation MongoDB** · [Confirmations d’écriture](https://www.mongodb.com/docs/manual/reference/write-concern/) · [Lecture linéarisable](https://www.mongodb.com/docs/manual/reference/read-concern-linearizable/) · [Maintenance des membres](https://www.mongodb.com/docs/manual/tutorial/perform-maintenance-on-replica-set-members/) · [Retard des secondaires](https://www.mongodb.com/docs/manual/reference/method/rs.printSecondaryReplicationInfo/).

### Questions complémentaires

#### 37. Qu’est-ce qu’un Arbitre (Arbiter) et pourquoi ne stocke-t-il pas de données ?

Un arbitre est un membre dont le rôle est de **voter lors des élections**. Dans un groupe composé d’un primaire, d’un secondaire et d’un arbitre, sa voix peut permettre au secondaire de réunir deux voix sur trois si le primaire devient injoignable. Comme l’arbitre ne sert aucune lecture et ne peut pas devenir primaire, il ne conserve aucune copie des données de l’application. Il ne peut donc pas confirmer la réplication d’une écriture.

#### 38. Comment vérifier la latence de réplication entre le Primary et les Secondaries ?

Depuis le primaire, on relève l’instant de la dernière opération appliquée par chaque membre qui stocke les données. Dans `mongosh`, on peut limiter l’affichage aux champs utiles :

```javascript
(rs.status().members
  .filter(m => ["PRIMARY", "SECONDARY"].includes(m.stateStr))
  .map(m => ({ serveur: m.name, role: m.stateStr, derniereOperation: m.optimeDate })))
```

La première ligne récupère les membres. La deuxième sélectionne le primaire et les secondaires. La troisième affiche leur adresse, leur rôle et l’horodatage de leur dernière opération appliquée. Si on lit `14:05:12` pour le primaire et `14:05:08` pour un secondaire, l’écart observé est de **4 secondes**. On mesure ici le décalage entre deux positions dans le journal de réplication. On peut répéter la mesure pendant des écritures pour suivre son évolution.

#### 39. Quelle commande MongoDB permet d’afficher le retard de réplication des membres secondaires ?

Dans `mongosh`, on peut obtenir directement le rapport de retard :

```javascript
rs.printSecondaryReplicationInfo()
```

On repère le serveur voulu dans le rapport, puis on lit son retard en secondes par rapport au primaire. Par exemple, `0 secs` indique que les positions comparées coïncident à cet instant. Une écriture ultérieure peut de nouveau creuser l’écart.

#### 40. Quelle est la différence entre la réplication asynchrone et synchrone ? Quel type utilise MongoDB ?

La différence porte sur **le moment où l’application reçoit sa confirmation**.

- Avec une réplication **synchrone**, la confirmation attend que les copies exigées aient pris en compte l’écriture.
- Avec une réplication **asynchrone**, le primaire peut répondre avant que les secondaires aient reproduit l’opération.

MongoDB réplique son journal de manière **asynchrone**. On peut toutefois régler l’attente du client pour chaque écriture. Avec `w: 1`, la confirmation du primaire suffit. Avec `w: "majority"`, il faut attendre que l’écriture atteigne la majorité requise. Les autres secondaires peuvent encore être en retard lorsque le client reçoit sa réponse.

#### 41. Peut-on modifier la configuration d’un Replica Set sans redémarrer les serveurs ?

Oui. Pour modifier un réglage du réplica set, comme la priorité d’un membre, on se connecte au primaire, on récupère la configuration avec `rs.conf()`, on modifie le champ voulu, puis on transmet le document modifié à `rs.reconfig(cfg)`, où `cfg` contient cette configuration. On relit ensuite `rs.conf()` pour vérifier la valeur enregistrée. Les processus restent démarrés, mais certaines modifications, par exemple un changement de priorité, peuvent déclencher une élection.

#### 42. Que se passe-t-il si un nœud Secondary est en retard de plusieurs minutes ?

Si on interroge ce secondaire, on peut obtenir une ancienne valeur. Par exemple, une correction apportée au titre d’un film il y a deux minutes peut manquer sur une copie qui a cinq minutes de retard. Tant qu’un membre accessible conserve dans son *oplog* toutes les opérations manquantes, le secondaire peut les récupérer et les appliquer pour rattraper le groupe. Si ces opérations ont déjà disparu du journal de toutes ses sources possibles, il faut effectuer une nouvelle synchronisation complète.

#### 43. Comment MongoDB gère-t-il les conflits de données lors de la réplication ?

Les écritures de l’application passent normalement par le primaire. Il enregistre les modifications dans son *oplog* et les secondaires les appliquent dans l’ordre prévu. Les copies suivent ainsi un historique commun.

Un historique peut néanmoins diverger pendant une bascule. Supposons que A confirme seul la correction d’un titre avec `w: 1`, puis soit isolé avant d’avoir transmis la modification. Si B devient primaire sans avoir reçu cette correction, A peut devoir l’annuler lorsqu’il rejoint le groupe. Cette annulation s’appelle un **rollback**. A reprend ensuite la réplication à partir de l’historique commun.

#### 44. Est-il possible d’avoir plusieurs Primarys simultanément dans un Replica Set ? Pourquoi ?

En fonctionnement normal, le groupe a **un seul primaire**. Pendant une coupure réseau, deux membres peuvent toutefois **se croire primaires** pendant un court instant. Par exemple, A n’a pas encore détecté son isolement alors que B vient d’être élu par la majorité. Seul le côté disposant de la majorité peut confirmer de nouvelles écritures avec `w: "majority"`. Quand A détecte qu’il a perdu le contact avec la majorité, il redevient secondaire.

#### 45. Pourquoi est-il déconseillé d’utiliser un Secondary pour des opérations d’écriture même en lecture préférée secondaire ?

Le réglage `readPreference: "secondary"` indique au pilote où envoyer les **lectures**. Les écritures ordinaires, comme `insertOne()` et `updateOne()`, doivent toujours passer par le primaire. Avec une connexion au réplica set, le pilote les dirige vers celui-ci. Si on se connecte directement à un secondaire et qu’on tente de modifier un film, le serveur refuse l’écriture, généralement avec l’erreur `NotWritablePrimary`.

#### 46. Quelles sont les conséquences d’un réseau instable sur un Replica Set ?

Les conséquences dépendent des membres qui peuvent encore communiquer :

- **Si le réseau ralentit**, les secondaires peuvent prendre du retard. Les lectures sur ces copies peuvent renvoyer une ancienne valeur et les écritures qui attendent plusieurs confirmations peuvent prendre plus de temps.
- **Si le primaire est isolé assez longtemps**, il abandonne son rôle. Les membres qui disposent encore d’une majorité peuvent élire un successeur. Des coupures répétées peuvent donc provoquer plusieurs élections et de brèves interruptions des écritures.
- **Si aucun groupe ne réunit une majorité**, aucun nouveau primaire ne peut être élu. La reprise des écritures dépend alors du rétablissement des communications.

Pour analyser l’incident, on rapproche les heures des élections dans les journaux MongoDB du retard relevé avec `rs.printSecondaryReplicationInfo()`.

**Documentation MongoDB** · [Rôle du primaire](https://www.mongodb.com/docs/manual/core/replica-set-primary/) · [Journal de réplication](https://www.mongodb.com/docs/manual/core/replica-set-oplog/) · [Annulation d’écritures après une bascule](https://www.mongodb.com/docs/manual/core/replica-set-rollbacks/).

[Partie 1 · Manipulations avec MongoDB et Cassandra](01-replication-mongodb-cassandra.md)
