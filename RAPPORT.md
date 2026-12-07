# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités et 50 clients simultanés. Table large : 18 colonnes d'attributs, 82,1 % de cases vides. Recherche à 3 critères : 7,9 ms (table large) contre 10,4 ms (EAV) | Pas la vitesse mais le modèle : en table large, chaque nouvelle famille d'équipements impose un 'ALTER TABLE' et laisse 82 % de cases vides. En EAV, chaque critère de plus coûte une jointure de plus, et les valeurs sont toutes du texte, donc sans typage ni contrainte | MongoDB range chaque équipement comme un document dont les attributs varient librement. Pas de cases vides et pas de jointure pour filtrer sur plusieurs attributs. |
| 2 | MongoDB | Location naïve : 19 locations confirmées pour 10 unités, contre 10 avec la location atomique. Lecture d'une fiche : p95 de 4,4 ms avec 1 client, 23,0 ms avec 16 clients, pour 1 502 lectures par seconde | Pas le modèle mais la latence sous forte charge : le p95 est multiplié par 5 de 1 à 16 clients, car les requêtes font la queue sur le même serveur. Chaque lecture refait tout le travail (index, lecture du document, envoi) alors que la fiche n'a pas changé. Et les paniers, données éphémères relues plusieurs fois, n'ont pas besoin d'être stockés durablement sur disque | Redis garde en mémoire les fiches les plus lues : une lecture devient un simple accès par clé sans requête. Il gère aussi l'expiration automatique, adaptée aux paniers.|
| 3 | Redis | Fiche avec 16 clients : p95 de 24,6 ms depuis MongoDB contre 13,2 ms depuis le cache, et 1 320 contre 1 902 lectures par seconde. Avec un cache de 10 s, un tarif périmé reste affiché 10,1 s. Un événement de navigation occupe 38 octets, soit 413 Go pour un an d'historique | Le cache est rapide car il lit en mémoire un document déjà prêt, par simple accès à une clé, sans index ni lecture disque. En échange, il peut servir une valeur périmée pendant toute sa durée de vie. Surtout, tout doit tenir en mémoire sur une seule machine : 413 Go d'historique ne tiennent pas, et si la machine tombe, les données sont perdues ou indisponibles | Cassandra répartit les données sur plusieurs nœuds et les écrit sur disque : le volume grandit en ajoutant des machines. Chaque donnée est copiée sur plusieurs nœuds, donc la panne d'un nœud ne fait rien perdre.|
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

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
