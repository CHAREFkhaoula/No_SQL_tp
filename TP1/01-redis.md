# TP1 · Prise en main de Redis

## Introduction

Une plateforme de cours peut avoir besoin de retrouver un profil étudiant, de compter les visites d’une page ou d’afficher un classement. Ces trois usages portent sur des données différentes et demandent des opérations différentes. Redis est un système de gestion de bases de données NoSQL de la famille **clé-valeur**. Il conserve les données en mémoire vive pour y accéder rapidement et propose plusieurs structures pour les organiser selon l’usage prévu.

Cette partie du TP se déroule sur un serveur Redis local, interrogé depuis le terminal Windows. Les premières manipulations suivent une donnée simple, de sa création jusqu’à sa suppression. Les suivantes montrent comment le choix d’une structure permet de conserver un ordre, d’éviter les doublons ou de classer des scores. Le dernier exercice relie deux clients au même serveur pour observer la transmission d’une notification en temps réel.

## Objectifs du TP

- Situer Redis parmi les quatre familles NoSQL et identifier la clé, la valeur et son type dans un exemple.
- Se connecter au serveur avec `redis-cli`, vérifier sa réponse avec `PING` et consulter les clés de la base logique sélectionnée.
- Créer, lire, modifier et supprimer une clé, incrémenter un compteur et vérifier le temps restant avant son expiration.
- Choisir une liste pour ordonner des cours, un ensemble pour enregistrer des présences uniques, un ensemble trié pour classer des scores ou un hash pour décrire un profil.
- Publier une notification depuis un client et vérifier sa réception dans un second client abonné au canal.
- Expliquer ce qui permet de retrouver des données après un redémarrage du serveur.

## Des premières clés aux ensembles d’utilisateurs

### 1. Le modèle clé-valeur et les familles NoSQL

Avec la commande `SET user:1234 "Khaoula"`, **`user:1234` est la clé** et **`"Khaoula"` est la valeur**, ici une chaîne de caractères. Le préfixe `user` et l’identifiant `1234` rendent le nom lisible pour la personne qui écrit l’application. Redis traite `user:1234` comme un seul nom. Pour retrouver le prénom, il suffit donc de demander `GET user:1234`.

Le tableau suivant situe ce mode d’accès parmi les quatre familles NoSQL étudiées.

| Famille NoSQL | Comment les données sont organisées | Exemple |
|---|---|---|
| Clé-valeur | Une clé donne accès à une valeur typée. | Redis |
| Documentaire | Les informations relatives à une entité sont regroupées dans un document pouvant contenir des tableaux et des sous-documents. | MongoDB |
| Orientée colonnes (familles de colonnes) | Les données sont organisées en partitions et en lignes, avec des colonnes regroupées selon les accès prévus. | Cassandra |
| Orientée graphes | Des nœuds représentent les entités et des relations les relient. | Neo4j |

### 2. Du terminal Windows au serveur Redis

Le **serveur** est le programme qui conserve les données en mémoire, reçoit les commandes et les exécute. Le **client** est le programme avec lequel je lui envoie ces commandes et lis ses réponses. Même sur un seul ordinateur, ces rôles restent distincts. On lance `redis-server` dans un premier terminal et on le laisse ouvert. On lance ensuite `redis-cli` dans un second terminal. CLI signifie *command-line interface*.

On ouvre le client **depuis Windows** avec cette ligne seule :

```cmd
redis-cli
```

L’invite attendue est `127.0.0.1:6379>`. L’adresse `127.0.0.1` désigne la machine locale (*localhost*) et `6379` est le port TCP par défaut de Redis.

### 3. Créer, lire, modifier et supprimer une clé

Les quatre opérations **CRUD** sont *Create* (créer), *Read* (lire), *Update* (modifier) et *Delete* (supprimer). Dans cet exemple, créer et modifier utilisent la même commande. C’est l’existence préalable de la clé qui détermine l’effet de `SET`.

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `SET demo "Bonjour"` | `OK` | Enregistre la chaîne « Bonjour » sous la clé `demo`. Le serveur confirme l’écriture. |
| `SET user:1234 "Khaoula"` | `OK` | Associe mon prénom à la clé de l’utilisateur 1234. La capture utilise « Samir ». |
| `GET user:1234` | `"Khaoula"` | Lit la chaîne en donnant uniquement sa clé. |
| `SET user:1234 "Khaoula CHAREF"` | `OK` | Variante personnelle pour tester *Update*. La même clé contient désormais mon nom complet. Les guillemets regroupent les deux mots en une seule valeur. |
| `GET user:1234` | `"Khaoula CHAREF"` | Vérifie la modification. |
| `DEL user:1234` | `(integer) 1` | Supprime la clé et sa valeur. Le nombre indique combien de clés ont effectivement été supprimées. |
| `DEL user:12346` | `(integer) 0` | La clé `user:12346` n’existe pas. Redis renvoie 0 car aucune clé n’a été supprimée. |
| `GET user:1234` | `(nil)` | Vérifie que le prénom n’est plus disponible après la suppression. |

#### Où se trouve la valeur après la réponse OK ?

Redis travaille en **mémoire vive (RAM)**. Quand le client affiche `OK`, la nouvelle valeur est disponible pour les lectures suivantes. Sa récupération après une panne dépend de la **persistance**, c’est-à-dire du mécanisme qui conserve des données sur disque. Un instantané **RDB** enregistre l’état de la base à un moment donné. On peut, par exemple, déclencher un instantané après un délai si assez de modifications ont eu lieu. Le journal **AOF**, lorsqu’il est activé, consigne les écritures. La fréquence de synchronisation sur disque influe sur les dernières opérations récupérables.


### 4. Compter les visites et comprendre les accès simultanés

La clé `1mars` représente le nombre de visites reçues pendant une journée. Dans mon exemple, il pourrait s’agir des visites de mon tableau de bord météo. Chaque ouverture de la page déclenche un incrément. Une même personne peut donc compter plusieurs fois.

| Commande Redis | Réponse attendue | Effet |
|---|---|---|
| `SET 1mars 0` | `OK` | Initialise le compteur à zéro au début de la manipulation. |
| `INCR 1mars` | `1` | Première visite. Redis ajoute 1 et renvoie la nouvelle valeur. |
| `INCR 1mars` | `2` | Deuxième visite. |
| `INCR 1mars` | `3` | Troisième visite. |
| `INCR 1mars` | `4` | Quatrième visite. |
| `INCR 1mars` | `5` | 	Le compteur atteint cinq visites. |
| `DECR 1mars` | `4` | Retranche une unité. |
| `DECR 1mars` | `3` | Retranche une deuxième unité. |
| `DECR 1mars` | `2` | 	Le compteur passe de trois à deux. |

**Que se passe-t-il si deux visites arrivent en même temps ?** Supposons que le compteur vaille 2. Si deux clients lisent chacun 2, calculent chacun 3 et écrivent chacun 3, une visite est perdue. Avec `INCR`, Redis réalise la lecture, l’addition et l’écriture en une seule opération **atomique**. Pour deux commandes `INCR` reçues par le même serveur, l’une renvoie 3, l’autre 4. Le total tient compte des deux visites.

### 5. Donner une durée de vie à une clé

Une session ou une valeur météo mise en cache peut devenir inutile après quelques minutes. Redis permet d’associer une expiration à la clé. **TTL** signifie *time to live*, le temps qui reste avant cette expiration.

| Commande Redis | Réponse attendue | Interprétation |
|---|---|---|
| `SET macle mavaleur` | `OK` | Crée la clé de démonstration et lui associe la chaîne `mavaleur`. |
| `TTL macle` | `-1` | La clé existe et aucune expiration n’est programmée. |
| `EXPIRE macle 120` | `1` | Programme l’expiration de cette clé dans 120 secondes, soit deux minutes. |
| `TTL macle` | Par exemple `112` | S’il s’est écoulé huit secondes depuis la commande EXPIRE, il reste environ 112 secondes sur les 120 initiales. |
| `DEL macle` | `1` si la clé existe encore | Permet de la retirer avant la fin des deux minutes. Si elle a déjà expiré, le résultat est 0. |
| `TTL macle` | `-2` | La clé est absente. La même réponse est obtenue après une expiration naturelle. |

**Exemple : ** La commande `SET meteo:paris:temperature "12" EX 120` enregistre une température d’exemple et programme son expiration en une seule opération. Le délai mesure l’âge de cette valeur. Le comportement en cas de mémoire pleine dépend, lui, de la politique d’**éviction** configurée. Redis peut retirer certaines clés ou refuser une écriture qui demande davantage de mémoire.

### 6. Représenter mes cours avec une liste

Une **liste** conserve la position des éléments et accepte les répétitions. La gauche correspond au début, la droite à la fin. J’utilise la clé `mesCours` pour retrouver l’ordre dans lequel deux cours ont été ajoutés.

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `RPUSH mesCours "BDA"` | `1` | Crée la liste si elle est absente et ajoute « BDA » (bases de données avancées) à droite. Le résultat est la longueur de la liste. |
| `RPUSH mesCours "Services Web"` | `2` | Ajoute le deuxième cours à droite. Les guillemets conservent l’espace dans son intitulé. |
| `GET mesCours` | Erreur `WRONGTYPE` | La clé existe, mais sa valeur est une liste. La commande GET attend une chaîne. La liste reste intacte. |
| `LRANGE mesCours 0 -1` | `BDA`, puis `Services Web` | Lit une plage de positions, bornes incluses. L’indice 0 désigne le premier élément, et −1 le dernier. |
| `LRANGE mesCours 0 0` | `BDA` | Les deux bornes désignent le premier élément. |
| `LRANGE mesCours 1 1` | `Services Web` | Les deux bornes désignent le deuxième élément. Le client numérote les lignes affichées à partir de 1, même si les indices Redis commencent à 0. |
| `LPOP mesCours` | `"BDA"` | Renvoie et retire le cours situé à gauche. |
| `LRANGE mesCours 0 -1` | `Services Web` | Vérifie qu’il reste un seul cours. |
| `RPUSH mesCours "Services Web"` | `2` | Ajoute une autre occurrence du cours. En répétant cette ligne quatre fois de plus, on obtient successivement 3, 4, 5 puis 6 |

**Pour tester les deux extrémités.** Avec `LPUSH mesCours "NoSQL"`, j’ajoute « NoSQL » en tête. La commande `LRANGE mesCours 0 0` permet alors de lire ce nouveau premier cours. Avec `RPOP mesCours`, je retire et récupère le dernier « Services Web ». Chaque retrait agit sur une seule occurrence.

### 7. Gérer des utilisateurs distincts avec un ensemble

Pour une liste de présence par exemple, chaque personne doit compter une seule fois. Un **ensemble** (*set*) contient des valeurs distinctes et son ordre d’affichage n’est pas garanti.

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `SADD utilisateurs "Augustin"` | `1` | Crée l’ensemble si nécessaire et ajoute le premier membre. |
| `SADD utilisateurs "Ines"` | `1` | Ajoute Ines au même ensemble.|
| `SADD utilisateurs "Khaoula"` | `1` | Ajoute mon prénom. |
| `SADD utilisateurs "Marc"` | `1` | Ajoute Marc pour la première fois. |
| `SADD utilisateurs "Marc"` | `0` | Marc est déjà présent. Ici, le résultat indique le nombre de nouveaux membres ajoutés par la commande. L’ensemble contient toujours quatre personnes. |
| `SMEMBERS utilisateurs` | Augustin, Ines, Khaoula et Marc | Affiche tous les membres. Les quatre noms peuvent apparaître dans un autre ordre. |
| `SREM utilisateurs "Marc"` | `1` | Retire Marc en indiquant sa valeur. Un ensemble ne fournit pas d’indice stable pour choisir un membre. |
| `SREM utilisateurs "Marc"` | `0` | Le membre a déjà été retiré. |
| `SMEMBERS utilisateurs` | Augustin, Ines et Khaoula | Vérifie les trois présences restantes. |

#### Réunir deux groupes

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `SADD autresUtilisateurs "Antoine"` | `1` | Ajoute Antoine au second groupe. |
| `SADD autresUtilisateurs "Philippe"` | `1` | Ajoute Philippe au même groupe. |
| `SUNION utilisateurs autresUtilisateurs` | Augustin, Ines, Khaoula, Antoine et Philippe | Renvoie les membres présents dans au moins un groupe. Les deux ensembles d’origine gardent leur contenu. |

**Mon test pour comprendre l’union.** Si j’exécute `SADD autresUtilisateurs "Khaoula"`, Redis répond 1 car ce prénom est nouveau dans le second groupe. En relançant `SUNION utilisateurs autresUtilisateurs`, je dois toujours retrouver **cinq prénoms distincts**. Mon prénom appartient aux deux groupes et figure une seule fois dans leur union.

## Classements et fiches utilisateurs

### 8. Classer quatre participants par score

Un ensemble permet de savoir qui participe à un exercice. Pour connaître aussi le classement, on utilise un **ensemble ordonné** (*sorted set*). Chaque membre y figure une seule fois et possède un score numérique. Redis maintient les membres dans l’ordre de leur score à mesure que le classement évolue.

Dans `redis-cli`, saisir les quatre lignes suivantes. Les notes sont des données d’exercice.

```redis
ZADD score4 19 "Augustin"
ZADD score4 18 "Ines"
ZADD score4 10 "Khaoula"
ZADD score4 8 "Philippe"
```

- `score4` est la clé commune aux quatre commandes. La première ligne crée l’ensemble s’il est absent et attribue 19 à Augustin.
- Les trois lignes suivantes attribuent respectivement 18 à Ines, 10 à Khaoula et 8 à Philippe. Pour chaque nouveau membre, Redis renvoie `(integer) 1`.
- Si l’on rejoue une ligne pour un membre déjà présent, Redis renvoie `0` avec cette syntaxe. Un nouveau score pour ce membre met à jour son classement.

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `ZRANGE score4 0 -1` | Philippe, Khaoula, Ines, Augustin | Les bornes 0 et −1 couvrent tout l’ensemble. Redis commence par le plus petit score, 8, et termine par 19. |
| `ZRANGE score4 0 1` | Philippe, Khaoula | Les deux bornes sont incluses. Les indices 0 et 1 correspondent aux deux scores les plus faibles. |
| `ZREVRANGE score4 0 -1` | Augustin, Ines, Khaoula, Philippe | Le classement commence cette fois par le score le plus élevé. |
| `ZRANK score4 "Augustin"` | `(integer) 3` | Trois participants ont un score inférieur au sien. Augustin occupe donc l’indice 3 en ordre croissant, soit la quatrième position. |
| `ZREVRANK score4 "Augustin"` | `(integer) 0` | En partant du meilleur score, Augustin occupe la première position. |

**Pourquoi garder un classement en cache ?** Lorsqu’une donnée demandée est absente de la mémoire, le système doit lire sur disque le bloc qui la contient. Cette lecture ajoute de la latence. Pour un classement consulté fréquemment, l’application peut conserver les résultats de référence dans une base relationnelle et maintenir le classement en RAM dans Redis. Elle peut alors lire les premiers scores directement. Quand un score change, elle doit aussi actualiser le cache.

### 9. Regrouper les champs d’un profil avec un hash

Un **hash** associe plusieurs paires *champ-valeur* à une seule clé. Par exemple, `user:11` identifie une fiche entière, `username` désigne un champ de cette fiche et `Khaoula` est sa valeur. Cette organisation permet de lire ou de modifier l’âge sans réécrire le prénom et l’adresse e-mail.

**Créer la fiche de Khaoula champ par champ.**:

```redis
HSET user:11 username "Khaoula"
HSET user:11 age 23
HSET user:11 email "khaoulacharef@gmail.com"
HGETALL user:11
```

- La première ligne crée la fiche si elle est absente et renseigne son champ `username`.
- La deuxième écrit `23` dans le champ `age`. La troisième ajoute le champ `email` à la même fiche.
- Chaque `HSET` renvoie `1` pour un champ nouvellement ajouté, ou `0` si le champ existait déjà. Un retour de 0 peut donc correspondre à une mise à jour réussie.
- `HGETALL user:11` affiche les trois couples. Dans le client en ligne de commande, chaque nom de champ est suivi de sa valeur. L’ordre des couples peut varier.

**Créer la fiche de Zineb en une seule commande.**.

```redis
HMSET user:4 username "Zineb" age 5 email "zineb@example.org"
HGETALL user:4
```

- `HMSET` lit successivement les couples `username / Zineb`, `age / 5` et `email / zineb@example.org`. La réponse attendue est `OK`. Cette syntaxe historique reste utilisable avec Redis 5.
- `HGETALL user:4` permet de vérifier les trois champs. 

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `HINCRBY user:4 age 4` | `(integer) 9` | Ajoute 4 au champ entier `age` de Zineb. Sa valeur passe de 5 à 9. Rejouer la commande ajouterait encore 4. |
| `HGET user:4 age` | `"9"` | Lit uniquement le champ demandé. HGET renvoie sa valeur sous forme de chaîne. |
| `HVALS user:4` | Les valeurs `"Zineb"`, `"9"` et `"zineb@example.org"` | Affiche les valeurs seules. Pour connaître le champ associé à chacune, utiliser HGETALL. |

**Des champs différents selon les utilisateurs.** Redis n’impose pas de schéma commun aux hashes. Par exemple, le hash de Khaoula (`user:11`) peut contenir un champ `formation`, même si celui de Zineb (`user:4`) contient uniquement `username`, `age` et `email`. On accède aux champs de chaque utilisateur à partir de sa clé. Les commandes de manipulation des hashes ne proposent pas de jointure entre utilisateurs comme en SQL. Lorsque le volume de données augmente, répartir les clés entre plusieurs serveurs permet de partager la charge.

## Notifications et bases logiques

### 10. Envoyer une notification entre deux terminaux

**Pub/Sub** signifie *publication/abonnement*. Un client s’abonne à un **canal**, c’est-à-dire à un nom choisi pour un sujet de communication. Un autre client publie un message sur ce canal. Le serveur le transmet aux clients abonnés à cet instant. Un client déconnecté au moment de la publication ne retrouvera pas le message en se reconnectant.

1. **Préparer deux fenêtres.** Utiliser le serveur local déjà démarré. Dans deux invites de commandes Windows, saisir `redis-cli` pour ouvrir deux connexions au même serveur. Garder les deux fenêtres visibles. Le terminal A recevra les messages et le terminal B les enverra.
2. **Abonner le terminal A.** Saisir la commande ci-dessous et attendre les deux confirmations avant de publier.

```redis
SUBSCRIBE mescours user:1
```

- Redis confirme d’abord `subscribe`, `mescours`, `1`, puis `subscribe`, `user:1`, `2`. Le nombre final de chaque confirmation indique combien d’abonnements ce client possède à cet instant.
- Les deux arguments sont des **noms de canaux**. Le nom `user:1` permet à l’application de cibler un sujet associé à l’utilisateur 1. Tout autre client abonné à ce nom recevra lui aussi le message.
- Laisser le terminal A à l’écoute. Saisir les publications dans **le terminal B**.

| Commande dans le terminal B | Réponse de B avec un seul abonné | Affichage attendu dans le terminal A |
|---|---|---|
| `PUBLISH mescours "Un nouveau cours sur MongoDB"` | `(integer) 1` | `message`, puis `mescours`, puis le texte du nouveau cours. |
| `PUBLISH user:1 "Bonjour Khaoula !"` | `(integer) 1` | `message`, puis `user:1`, puis `Bonjour Khaoula !`. |

Le retour de `PUBLISH` renseigne ici sur les clients auxquels Redis a transmis le message. Il ne prouve pas qu’une personne a lu la notification. Les canaux de publication sont indépendants des clés de données : publier sur `mescours` n’ajoute aucun élément à la liste de cours.

#### Écouter plusieurs canaux à partir d’un préfixe

Le terminal **A** reçoit les notifications et le terminal **B** les publie. Tous deux sont connectés au même serveur Redis. L’objectif est de publier deux fois le même texte en changeant uniquement le nom du canal, puis d’observer lequel des deux messages arrive dans A.

**1. Dans A, terminer l’abonnement précédent.**

Appuyer sur **Ctrl+C** pour interrompre l’écoute. Si A affiche de nouveau l’invite Windows (par exemple `C:\Users\Lenovo>`), saisir `redis-cli` pour ouvrir une nouvelle connexion au serveur local. Si A affiche déjà `127.0.0.1:6379>`, passer directement à l’étape 2.

**2. Dans A, choisir les canaux à écouter.**

```redis
PSUBSCRIBE mes*
```

`PSUBSCRIBE` abonne le client à un **motif**, c’est-à-dire une règle appliquée au nom des canaux. Dans `mes*`, les lettres `mes` doivent apparaître au début et l’étoile accepte zéro, un ou plusieurs caractères à leur suite. Un seul abonnement couvre ainsi `mescours` et `mesnotes`.

A affiche la confirmation suivante :

```text
1) "psubscribe"
2) "mes*"
3) (integer) 1
```

La première ligne confirme l’abonnement, la deuxième rappelle le motif choisi et la troisième indique que cette connexion a **un abonnement actif**. Laisser A ouvert. Les deux commandes suivantes se tapent dans B.

**3. Dans B, publier sur le canal `mesnotes`.**

```redis
PUBLISH mesnotes "Une nouvelle note est arrivée !"
```

`PUBLISH` envoie un message. Son premier argument, `mesnotes`, désigne le canal de destination. Son deuxième argument est le texte à transmettre. Les guillemets permettent de saisir toute la phrase comme un seul argument.

Avec A comme seul abonné, **B affiche `(integer) 1`** : Redis a transmis le message à un client. Au même moment, **A affiche quatre lignes** :

```text
1) "pmessage"
2) "mes*"
3) "mesnotes"
4) "Une nouvelle note est arrivée !"
```

| Ligne dans A | Signification |
|---|---|
| `pmessage` | Le message est arrivé grâce à un abonnement par motif. |
| `mes*` | C’est la règle d’écoute choisie par A. |
| `mesnotes` | C’est le nom exact du canal sur lequel B a publié. |
| `Une nouvelle note est arrivée !` | C’est le contenu du message transmis. |

**4. Dans B, publier le même texte sur le canal `notes`.**

```redis
PUBLISH notes "Une nouvelle note est arrivée !"
```

Cette fois, **B affiche `(integer) 0`** et **aucune nouvelle ligne n’apparaît dans A**. Le canal `notes` ne correspond pas au motif `mes*` et aucun autre client n’y est abonné dans cet exemple. Le zéro indique que la publication a eu zéro destinataire. A reste à l’écoute et recevra la prochaine publication sur `mesnotes`.

### 11. Explorer les clés et changer de base logique

Dans une installation Redis autonome avec la configuration par défaut, le serveur propose **16 bases logiques**, numérotées de 0 à 15. Une nouvelle connexion utilise la base 0. Le choix de la base s’applique à la connexion qui exécute la commande. Pour cet essai, continuant dans **le terminal B**, disponible après les publications.

| Commande à saisir dans B | Résultat attendu | Interprétation |
|---|---|---|
| `KEYS *` | Les noms des clés présentes dans la base 0 | L’étoile accepte tous les noms. Après les manipulations, on peut notamment retrouver `score4`, `user:11` et `user:4`. La liste dépend des données du serveur, y compris les clés créées par d’autres clients. |
| `SELECT 1` | `OK` | B travaille maintenant dans la base 1. L’invite du client indique généralement `[1]`. |
| `KEYS *` | Une liste vide si la base 1 est inutilisée | Cette réponse décrit le contenu de la base 1. Les clés de la base 0 restent en place. |
| `SELECT 0` | `OK` | B revient à la base initiale. |
| `KEYS *` | Les clés présentes dans la base 0 | On retrouve le classement et les fiches créées dans cette base. |

- **Clés et canaux.** Les bases logiques séparent les clés. Les canaux Pub/Sub sont communs aux bases du serveur. Un simple abonnement ne crée donc aucune entrée dans la sortie de `KEYS *`.
- **Volume de données.** `KEYS *` convient à cette petite base de TP. Sur une grande base, la commande parcourt toutes les clés et peut bloquer le serveur pendant ce parcours. `SCAN` permet de les parcourir progressivement.
- **Après une panne.** Changer de base, fermer le client ou obtenir `OK` après une écriture ne déclenche pas une sauvegarde sur disque. La récupération dépend des instantanés RDB et de la configuration du journal AOF. Les écritures les plus récentes peuvent donc manquer après un redémarrage imprévu.

