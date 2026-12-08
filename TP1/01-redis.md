# TP1 · Prise en main de Redis
**Khaoula CHAREF — Université Sorbonne Paris Nord**

## Vidéo 1 · Des premières clés aux ensembles d’utilisateurs

### 1. Objectif et modèle de données

Comment garder le prénom d’un utilisateur, compter les visites d’une page et retrouver les cours dans leur ordre d’ajout ? Ces trois questions se traitent dans Redis en choisissant une **clé** puis un **type de valeur** adapté. La clé est le nom qui identifie une donnée dans la base. Par exemple, dans `user:1234`, le préfixe `user` rappelle ce que je représente et `1234` identifie l’utilisateur.Redis lit le tout comme une seule clé. La valeur associée peut être une chaîne comme `"Khaoula"`, mais aussi une collection.

| Famille NoSQL du cours | Comment les données sont organisées | Exemple |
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
| `DEL user:12346` | `(integer) 0` | Comme sur la capture, le dernier chiffre change. Cette autre clé est absente dans l’exemple. |
| `GET user:1234` | `(nil)` | Vérifie que le prénom n’est plus disponible après la suppression. |

#### Où se trouve la valeur après la réponse OK ?

Redis travaille en **mémoire vive (RAM)**. Quand le client affiche `OK`, la nouvelle valeur est disponible pour les lectures suivantes. Sa récupération après une panne dépend de la **persistance**, c’est-à-dire du mécanisme qui conserve des données sur disque. Un instantané **RDB** enregistre l’état de la base à un moment donné. On peut, par exemple, déclencher un instantané après un délai si assez de modifications ont eu lieu. Le journal **AOF**, lorsqu’il est activé, consigne les écritures. La fréquence de synchronisation sur disque influe sur les dernières opérations récupérables.

Dans mon projet de données météo, je pourrais garder les relevés historiques dans la base principale et mettre la dernière température d’une ville dans Redis pour l’afficher rapidement. Si cette valeur de cache disparaît, l’application peut la reconstruire à partir des relevés conservés.

### 4. Compter les visites et comprendre les accès simultanés

La clé `1mars` de la vidéo représente le nombre de visites reçues pendant une journée. Dans mon exemple, il pourrait s’agir des visites de mon tableau de bord météo. Chaque ouverture de la page déclenche un incrément. Une même personne peut donc compter plusieurs fois.

| Commande Redis | Réponse attendue | Effet |
|---|---|---|
| `SET 1mars 0` | `OK` | Initialise le compteur à zéro au début de la manipulation. |
| `INCR 1mars` | `1` | Première visite. Redis ajoute 1 et renvoie la nouvelle valeur. |
| `INCR 1mars` | `2` | Deuxième visite. |
| `INCR 1mars` | `3` | Troisième visite. |
| `INCR 1mars` | `4` | Quatrième visite. |
| `INCR 1mars` | `5` | Cinquième visite, comme à la fin de la première capture du compteur. |
| `DECR 1mars` | `4` | Retranche une unité. |
| `DECR 1mars` | `3` | Retranche une deuxième unité. |
| `DECR 1mars` | `2` | Laisse le compteur à deux, comme sur la capture suivante. |

**Que se passe-t-il si deux visites arrivent en même temps ?** Supposons que le compteur vaille 2. Si deux clients lisent chacun 2, calculent chacun 3 et écrivent chacun 3, une visite est perdue. Avec `INCR`, Redis réalise la lecture, l’addition et l’écriture en une seule opération **atomique**. Pour deux commandes `INCR` reçues par le même serveur, l’une renvoie 3, l’autre 4. Le total tient compte des deux visites.

### 5. Donner une durée de vie à une clé

Une session ou une valeur météo mise en cache peut devenir inutile après quelques minutes. Redis permet d’associer une expiration à la clé. **TTL** signifie *time to live*, le temps qui reste avant cette expiration.

| Commande Redis | Réponse attendue | Interprétation |
|---|---|---|
| `SET macle mavaleur` | `OK` | Crée la clé de démonstration et lui associe la chaîne `mavaleur`. |
| `TTL macle` | `-1` | La clé existe et aucune expiration n’est programmée. |
| `EXPIRE macle 120` | `1` | Programme l’expiration de cette clé dans 120 secondes, soit deux minutes. |
| `TTL macle` | Par exemple `112` | Sur la capture, environ huit secondes se sont écoulées. La valeur affichée sur mon poste dépendra du temps que je mets à saisir la commande. |
| `DEL macle` | `1` si la clé existe encore | Permet de la retirer avant la fin des deux minutes. Si elle a déjà expiré, le résultat est 0. |
| `TTL macle` | `-2` | La clé est absente. La même réponse est obtenue après une expiration naturelle. |

**Variante personnelle.** La commande `SET meteo:paris:temperature "12" EX 120` enregistre une température d’exemple et programme son expiration en une seule opération. Le délai mesure l’âge de cette valeur. Le comportement en cas de mémoire pleine dépend, lui, de la politique d’**éviction** configurée. Redis peut retirer certaines clés ou refuser une écriture qui demande davantage de mémoire.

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
| `RPUSH mesCours "Services Web"` | `2` | Ajoute une autre occurrence du cours. En répétant cette ligne quatre fois de plus, on obtient successivement 3, 4, 5 puis 6, comme sur la capture. |

**Pour tester les deux extrémités.** Avec `LPUSH mesCours "NoSQL"`, j’ajoute « NoSQL » en tête. La commande `LRANGE mesCours 0 0` permet alors de lire ce nouveau premier cours. Avec `RPOP mesCours`, je retire et récupère le dernier « Services Web ». Chaque retrait agit sur une seule occurrence.

### 7. Gérer des utilisateurs distincts avec un ensemble

Pour une liste de présence, chaque personne doit compter une seule fois. Un **ensemble** (*set*) contient des valeurs distinctes et son ordre d’affichage n’est pas garanti. Je reprends les prénoms de la capture et remplace « Samir » par « Khaoula ».

| Commande Redis | Réponse attendue | Explication |
|---|---|---|
| `SADD utilisateurs "Augustin"` | `1` | Crée l’ensemble si nécessaire et ajoute le premier membre. |
| `SADD utilisateurs "Ines"` | `1` | Ajoute un nouveau membre. Je garde l’orthographe de la capture pour reproduire exactement la valeur. |
| `SADD utilisateurs "Khaoula"` | `1` | Ajoute mon prénom. |
| `SADD utilisateurs "Marc"` | `1` | Ajoute Marc pour la première fois. |
| `SADD utilisateurs "Marc"` | `0` | Marc est déjà présent. Ici, le résultat indique le nombre de nouveaux membres ajoutés par la commande. L’ensemble contient toujours quatre personnes. |
| `SMEMBERS utilisateurs` | Augustin, Ines, Khaoula et Marc | Affiche tous les membres. Les quatre noms peuvent apparaître dans un autre ordre. |
| `SREM "Marc"` | Erreur de nombre d’arguments | Cette tentative visible sur la capture fournit un seul argument. Redis attend la clé de l’ensemble suivie du membre à retirer. |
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

### Bilan de la vidéo 1

Pour retrouver un prénom par identifiant, une chaîne et la commande GET suffisent. Pour compter les ouvertures de mon tableau de bord, INCR permet à plusieurs clients de modifier le même compteur sans perdre d’incrément. Pour les cours, la liste conserve l’ordre et les répétitions. Pour les présences, l’ensemble garantit l’unicité des membres. Le choix du type de valeur détermine donc à la fois les informations conservées et les commandes que je peux utiliser.
