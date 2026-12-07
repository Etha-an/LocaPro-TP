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
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?

  Il faut R + W > N, soit R + W > 3 : alors les copies lues et les copies écrites ont forcément au moins un nœud en commun, qui détient la dernière écriture. Les couples possibles sont (1, 3), (2, 2), (3, 1), (2, 3), (3, 2) et (3, 3). Le plus courant est (2, 2), c'est-à-dire QUORUM en lecture et en écriture. Avec (1, 1) ou (1, 2), on peut lire une copie pas encore à jour.

- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

  QUORUM attend la réponse de 2 copies sur 3 : avec un nœud en panne, il en reste 2, donc la lecture réussit (15,6 ms mesurés). ALL attend les 3 copies : une seule manque, et la lecture échoue (NoHostAvailable). QUORUM garde donc à la fois la disponibilité face à une panne et, avec des écritures en QUORUM, la relecture de la dernière écriture.


## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
