# TP2 · Réplication et tolérance aux pannes avec MongoDB

## Partie 2 · Questions

On étudie les rôles des membres d’un *replica set*, sa configuration et son comportement en cas de panne. La numérotation reprend celle du sujet, qui passe de la question 35 à la question 37.

### Compréhension de base

#### 1. Qu’est-ce qu’un Replica Set dans MongoDB ?

#### 2. Quel est le rôle du Primary dans un Replica Set ?

#### 3. Quel est le rôle essentiel des Secondaries ?

#### 4. Pourquoi MongoDB n’autorise-t-il pas les écritures sur un Secondary ?

#### 5. Qu’est-ce que la cohérence forte dans le contexte MongoDB ?

#### 6. Quelle est la différence entre `readPreference` : "primary" et "secondary" ?

#### 7. Dans quel cas pourrait-on souhaiter lire sur un Secondary malgré les risques ?

### Commandes et configuration

#### 8. Quelle commande permet d’initialiser un Replica Set ?

#### 9. Comment ajouter un nœud à un Replica Set après son initialisation ?

#### 10. Quelle commande permet d’afficher l’état actuel du Replica Set ?

#### 11. Comment identifier le rôle actuel (Primary / Secondary / Arbitre) d’un nœud ?

#### 12. Quelle commande permet de forcer le basculement du Primary ?

#### 13. Comment peut-on désigner un nœud comme Arbitre ? Pourquoi le faire ?

#### 14. Donnez la commande pour configurer un nœud secondaire avec un délai de réplication ( `slaveDelay` ).

### Résilience et tolérance aux pannes

#### 15. Que se passe-t-il si le Primary tombe en panne et qu’il n’y a pas de majorité ?

#### 16. Comment MongoDB choisit-il un nouveau Primary ? Quels critères utilise-t-il ?

#### 17. Qu’est-ce qu’une élection dans MongoDB ?

#### 18. Que signifie auto-dégradation du Replica Set ? Dans quel cas cela survient-il ?

#### 19. Pourquoi est-il conseillé d’avoir un nombre impair de nœuds dans un Replica Set ?

#### 20. Quelles conséquences a une partition réseau sur le fonctionnement du cluster ?

### Scénarios pratiques

#### 21. Vous avez 3 nœuds : 27017 (Primary) , 27018 (Secondary) , et 27019 (Arbitre) . Que se passe-t-il si le Primary devient injoignable ?

#### 22. Vous avez configuré un Secondary avec un `slaveDelay` de 120 secondes. Quelle est son utilité ? Quels usages peut-on en faire dans la vraie vie ?

#### 23. Un client exige une lecture toujours à jour, même en cas de bascule. Quelles options de `readConcern` et `writeConcern` recommanderiez-vous ?

#### 24. Dans une application critique, vous voulez garantir que l’écriture est confirmée par au moins deux nœuds. Quelle option de `writeConcern` devez-vous utiliser ?

#### 25. Un étudiant a lu depuis un Secondary et récupéré une donnée obsolète. Expliquez pourquoi et comment éviter cela.

#### 26. Montrez la commande pour vérifier quel nœud est actuellement Primary dans votre Replica Set.

#### 27. Expliquez comment forcer une bascule manuelle du Primary sans interruption majeure.

#### 28. Décrivez la procédure pour ajouter un nouveau nœud secondaire dans un Replica Set en fonctionnement.

#### 29. Quelle commande permet de retirer un nœud défectueux d’un Replica Set ?

#### 30. Comment configurer un nœud secondaire pour qu’il soit caché (non visible aux clients) ? Pourquoi ferait-on cela ?

#### 31. Montrez comment modifier la priorité d’un nœud afin qu’il devienne le Primary préféré.

#### 32. Expliquez comment vérifier le délai de réplication d’un Secondary par rapport au Primary.

#### 33. Que fait la commande `rs.freeze()` et dans quel scénario est-elle utile ?

#### 34. Comment redémarrer un Replica Set sans perdre la configuration ?

#### 35. Expliquez comment surveiller en temps réel la réplication via les logs MongoDB ou commandes shell.

### Questions complémentaires

#### 37. Qu’est-ce qu’un Arbitre (Arbiter) et pourquoi ne stocke-t-il pas de données ?

#### 38. Comment vérifier la latence de réplication entre le Primary et les Secondaries ?

#### 39. Quelle commande MongoDB permet d’afficher le retard de réplication des membres secondaires ?

#### 40. Quelle est la différence entre la réplication asynchrone et synchrone ? Quel type utilise MongoDB ?

#### 41. Peut-on modifier la configuration d’un Replica Set sans redémarrer les serveurs ?

#### 42. Que se passe-t-il si un nœud Secondary est en retard de plusieurs minutes ?

#### 43. Comment MongoDB gère-t-il les conflits de données lors de la réplication ?

#### 44. Est-il possible d’avoir plusieurs Primarys simultanément dans un Replica Set ? Pourquoi ?

#### 45. Pourquoi est-il déconseillé d’utiliser un Secondary pour des opérations d’écriture même en lecture préférée secondaire ?

#### 46. Quelles sont les conséquences d’un réseau instable sur un Replica Set ?

[Partie 1 · Manipulations avec MongoDB et Cassandra](01-replication-mongodb-cassandra.md)
