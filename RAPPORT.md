# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités et 50 clients simultanés. Table large : 18 colonnes d'attributs, 82,1 % de cases vides. Recherche à 3 critères : 7,9 ms (table large) contre 10,4 ms (EAV) | Pas la vitesse mais le modèle : en table large, chaque nouvelle famille d'équipements impose un 'ALTER TABLE' et laisse 82 % de cases vides. En EAV, chaque critère de plus coûte une jointure de plus, et les valeurs sont toutes du texte, donc sans typage ni contrainte | MongoDB range chaque équipement comme un document dont les attributs varient librement. Pas de cases vides et pas de jointure pour filtrer sur plusieurs attributs. |
| 2 | MongoDB | Location naïve : 19 locations confirmées pour 10 unités, contre 10 avec la location atomique. Lecture d'une fiche : p95 de 4,4 ms avec 1 client, 23,0 ms avec 16 clients, pour 1 502 lectures par seconde | Pas le modèle mais la latence sous forte charge : le p95 est multiplié par 5 de 1 à 16 clients, car les requêtes font la queue sur le même serveur. Chaque lecture refait tout le travail (index, lecture du document, envoi) alors que la fiche n'a pas changé. Et les paniers, données éphémères relues plusieurs fois, n'ont pas besoin d'être stockés durablement sur disque | Redis garde en mémoire les fiches les plus lues : une lecture devient un simple accès par clé sans requête. Il gère aussi l'expiration automatique, adaptée aux paniers.|
| 3 | Redis | Fiche avec 16 clients : p95 de 24,6 ms depuis MongoDB contre 13,2 ms depuis le cache, et 1 320 contre 1 902 lectures par seconde. Avec un cache de 10 s, un tarif périmé reste affiché 10,1 s. Un événement de navigation occupe 38 octets, soit 413 Go pour un an d'historique | Le cache est rapide car il lit en mémoire un document déjà prêt, par simple accès à une clé, sans index ni lecture disque. En échange, il peut servir une valeur périmée pendant toute sa durée de vie. Surtout, tout doit tenir en mémoire sur une seule machine : 413 Go d'historique ne tiennent pas, et si la machine tombe, les données sont perdues ou indisponibles | Cassandra répartit les données sur plusieurs nœuds et les écrit sur disque : le volume grandit en ajoutant des machines. Chaque donnée est copiée sur plusieurs nœuds, donc la panne d'un nœud ne fait rien perdre.|
| 4 | Cassandra | Écriture : 1 817 événements par seconde. 20 dernières pages d'un client : 15,3 ms, en lisant une seule partition. Question hors clé avec 'ALLOW FILTERING' : 110,5 ms, soit 7 fois plus. Avec un nœud en panne, ONE et QUORUM répondent (15,5 et 15,6 ms), ALL échoue (NoHostAvailable) | Pas le volume ni la panne mais les relations : une table sert une seule requête, et Cassandra n'a pas de jointure. "Qui a regardé l'équipement 7 ?" est refusée, ou lit toute la table avec 'ALLOW FILTERING'. Pour les clients qui ont loué cet équipement ont aussi loué, il faudrait enchaîner plusieurs requêtes et croiser les résultats dans l'application, ou dupliquer les données dans une table par question | Neo4j range les clients et les équipements comme des nœuds reliés par des relations  "a loué". Suivre un lien coûte le même prix quelle que soit la taille de la base : "ont aussi loué" devient un simple parcours de deux sauts.|
| 5 | Neo4j | Recommandation à 2 sauts : 12,2 ms en Cypher contre 71,1 ms en SQL. À 3 sauts : 45,9 ms contre 2 704,8 ms. Recherche "ponceuse pour la terrasse" par le nom : seuls 21 des 50 équipements trouvés servent à la terrasse et 337 équipements pour la terrasse sont introuvables par le nom | Pas les relations mais le sens : l'écart avec SQL grandit à chaque saut, car SQL refait une jointure sur toute la table alors que Neo4j suit seulement les liens des noeuds atteints. Mais le graphe ne connaît que les noms et les liens. Il ne trouve pas un équipement qui ne porte pas le mot cherché et n'est relié à rien de ce que le client a loué, comme un nettoyeur haute pression pour une terrasse | Une base vectorielle représente chaque équipement et chaque recherche par un vecteur qui encode leur sens. Elle trouve les équipements proches de "ponceuse pour la terrasse" même sans le mot exact et sans lien dans le graphe.|
| 6 | pgvector | Index HNSW en distance cosinus : aucun réglage n'atteint un rappel de 0,95, le meilleur est 0,833 avec 'ef_search' = 320. MRR par type de requête (mots / sens / fusion) : mots-clés 1,0 / 0,5 / 1,0. Intention 0,62 / 0,77 / 0,88. Référence 1,0 / 0,0 / 0,81 | Pas le sens mais l'exactitude : le sens gagne sur les requêtes d'intention (0,77 contre 0,62) mais perd sur les mots-clés (0,5) et échoue totalement sur les références (0,0). Une référence comme "KT-218" n'a pas de sens à comparer : son vecteur ne ressemble à rien, seule la correspondance exacte des caractères la retrouve. Et l'index est approché même au réglage maximal, il rate 17 % des vrais voisins. La fusion garde le meilleur des deux, sans égaler les mots sur les références | Aucune base ne fait tout : chaque donnée de LocaPro a trouvé la sienne. L'étape 7 doit les faire travailler ensemble sur une même location, et rester cohérente si l'une d'elles tombe.|
| 7 | Assemblage | Location de 2 articles sur quatre bases : 128,5 ms en directe, 104,1 ms en fiable. Panne du graphe sur 7 des 20 locations : en directe, 7 locations vues en erreur et 7 incohérences restantes. En fiable, 0 erreur vue, 7 événements en attente et 36 incohérences pendant la panne, puis 0 après un rattrapage de 430,9 ms | Pas une base mais la cohérence entre bases : aucune transaction ne couvre les quatre. En directe, une panne au milieu laisse les bases en désaccord, et le client voit une erreur alors que sa réservation est passée. La boîte d'envoi corrige cela, mais seulement à terme : tant que le graphe est en panne, les autres bases restent en retard sur PostgreSQL | Chaque donnée a sa base, PostgreSQL est la référence, et la boîte d'envoi propage le reste de façon rejouable. L'architecture finale fixe pour chaque donnée sa base, son nombre de copies et son niveau de garantie.|

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?

  Il faut R + W > N, soit R + W > 3 : alors les copies lues et les copies écrites ont forcément au moins un nœud en commun, qui détient la dernière écriture. Les couples possibles sont (1, 3), (2, 2), (3, 1), (2, 3), (3, 2) et (3, 3). Le plus courant est (2, 2), c'est-à-dire QUORUM en lecture et en écriture. Avec (1, 1) ou (1, 2), on peut lire une copie pas encore à jour.

- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

  QUORUM attend la réponse de 2 copies sur 3 : avec un nœud en panne, il en reste 2, donc la lecture réussit (15,6 ms mesurés). ALL attend les 3 copies : une seule manque, et la lecture échoue (NoHostAvailable). QUORUM garde donc à la fois la disponibilité face à une panne et, avec des écritures en QUORUM, la relecture de la dernière écriture.


## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?

  PostgreSQL est la référence : c'est lui qui décide si la réservation existe (parc suffisant, tout ou rien). En l'écrivant en premier, aucune autre base ne parle d'une réservation refusée. L'événement est écrit dans la même transaction pour que la réservation et la trace de ce qu'il reste à faire soient validées ensemble ou pas du tout : une réservation ne peut pas exister sans son événement, ni l'inverse.

- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?

  En directe, 7 clients sur 20 voient une erreur alors que leur réservation est validée, et 7 incohérences restent, même après le retour du graphe. En fiable, aucun client ne voit d'erreur. Pendant la panne, on compte 36 incohérences et 7 événements en attente, puis 0 incohérence après le rattrapage.

- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?

  Supprimer une fiche du cache deux fois donne le même résultat. Une ligne Cassandra réécrite avec la même clé remplace l'ancienne. Dans le graphe, MERGE ne crée la relation que si elle n'existe pas. Le classement Redis n'est pas rejouable seul (ZINCRBY ajoute à chaque fois) : un ensemble Redis retient les réservations déjà comptées. Sans cela, un événement repris après une interruption compterait deux fois les locations et créerait des relations en double.

- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

  Elle garantit la cohérence à terme : toute réservation validée finit par être propagée à toutes les bases, sans perte ni double compte. Elle ne garantit pas que les bases soient d'accord à chaque instant : une recommandation peut ignorer une location tant que le graphe est en panne, sans limite de durée fixée. Une seule transaction sur quatre bases demanderait une validation à deux phases : elle bloquerait la réservation dès qu'une base est en panne, ralentirait chaque location, et Redis, Cassandra et Neo4j ne la permettent pas entre eux.


## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 | Transaction tout ou rien, parc jamais négatif (UPDATE conditionnel). Fait référence pour les autres bases | 10 locations confirmées pour 10 unités et 50 clients simultanés (étape 1), 0 incohérence après rattrapage (étape 7) |
| Catalogue des équipements | MongoDB | 1 | Écriture atomique par document | 0 case vide au lieu de 82,1 % en table large, fiche lue d'un bloc. Location atomique : 10 confirmées pour 10 unités, contre 19 en naïf |
| Panier | Redis (hash) | 1 | En mémoire, expire après 30 min sans activité. Peut être perdu si Redis tombe, ce qui est acceptable pour une donnée éphémère | Ajout atomique (HINCRBY), expiration vérifiée entre 1 700 et 1 800 s (étape 3) |
| Cache des fiches, équipements les plus loués | Redis (chaîne JSON, ensemble trié) | 1 | Cache : copie qui peut être périmée jusqu'à son expiration. Classement mis à jour à chaque location | p95 à 16 clients : 13,2 ms depuis le cache contre 24,6 ms depuis MongoDB. Tarif périmé affiché 10,1 s avec un cache de 10 s |
| Historique de navigation | Cassandra | 3 | QUORUM en lecture et en écriture (R + W > N) : relit la dernière écriture et survit à la panne d'un nœud | 1 817 écritures par seconde, 15,3 ms pour les 20 dernières pages. Un an d'historique = 413 Go, trop pour la mémoire de Redis. QUORUM répond avec 2 nœuds sur 3, ALL échoue |
| Recommandations | Neo4j | 1 | Cohérence à terme : mis à jour par la boîte d'envoi, peut ignorer une location tant que le graphe est en panne | « Ont aussi loué » : 12,2 ms contre 71,1 ms en SQL à 2 sauts, 45,9 ms contre 2 704,8 ms à 3 sauts |
| Recherche (mots et sens) | PostgreSQL (plein texte et pgvector) | 1 | Résultats approchés : index HNSW, rappel@10 de 0,833. La fusion mots + sens compense | MRR de la fusion : 1,0 en mots-clés, 0,88 en intention, 0,81 en référence, contre 0,0 pour le sens seul sur les références |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**

PostgreSQL, parce que c'est la seule base que chaque location traverse et qu'elle tourne sur une seule machine. Toutes les réservations passent par lui et verrouillent les lignes du parc : sur un équipement très demandé, les clients attendent les uns après les autres. Cassandra se répartit en ajoutant des nœuds et Redis absorbe les lectures, mais PostgreSQL ne grandit pas de la même façon. La propagation suivrait de près : propager() traite les événements un par un (430,9 ms pour 7 événements). Avec cent fois plus de locations, la boîte d'envoi se remplirait plus vite qu'elle ne se vide, et les recommandations et le classement prendraient de plus en plus de retard.

