# Rapport · Projet TP dirigé LocaPro

**Étudiant :** Voir ametice

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL |On a 10 locations confirmé (sur 10 unité et 50 clients). Le catalogue à 18 colonnes d'attributs avec 82.1% qui sont vides. Une recherche à 3 critères avec table large prend 3.185ms et pour l'EAV 5.731ms. l'EAV a besoin de 3 jointures|Pour la vitesse il n'y a pas vraiment de limite, PostgreSQL reste bien pour ce genre de cas et gagranti l'abscence de surréservation. La seul contrainte est que beacoup de colonnes sont vides pour la table large, ou alors il faut faire plusieurs jointure qui peuvent être couteuse avec EAV. | On passe à la suivante car mangodb corrige exactement ce problème, chaque équipement à ces propres attribut ce qui retire toutes ces colonnes vides pour la table large et évite de rajouter une jointure pour un nouveau critère comme pour l'EAV.|
| 2 | MongoDB | La location naïf a 46 location pour 10 unités. La version atomique en a confirmé 10. Le p95 pour les lectures est de 0.614 pour 1 client et 1.925 pour 16. le débit de lecture est de 13553 lectures/s | La limite est que cette mise à jour naïve peut provoquer une surréservation. ceci est corrigé par l'opération atomique. Une autre limite est que si il y a une forte charge, ces lectures répétées des fiches augmente la latence| On va passer à redis, qui mettra en cache les fiches qui sont consultées souvent et qui gère les donnée éphémères comme les paniers|
| 3 | Redis | Avec 16 clients, on passe d'un p95 de 2.03ms avec mongoDB à 1.415ms avec redis et son cache. Le débit lui passe de 13125 à 20794 lectures/s. Un tarif peut rester perimer 10s. L'historique consomme 38octet par évenement, c'est à dire 413Go/an| La cache accelère les lectures mais la limite est qu'il peut servir une valeur périmée (jusqu'à son expiration), et garder un an d'historique mémoire prendrait beacoup d'espace.| On va passer à casssandra qui va permettre de stocker et répartir le grand volume d'évenement de navigation sans pour autant tout conserver dans al mémoire d'une unique machine.|
| 4 | Cassandra | débit écriture : 2316 évent/s. Pour la lecture des 20 première page d'un client il y a une médiane de 3.858ms. Requête hors clé avec ALLOW FILTERING : médiane 52.762 ms. Avec 3 noeuds : ONE répond en 2.256 ms, QUORUM en 2.598 ms, ALL en 3.503 ms. Avec 2 nœuds : ONE répond en 3.65 ms, QUORUM en 3.798 ms, tandis que ALL échoue.| Malgrès que cassandra gère très bien l'écriture volumineuse et resiste à des pannes avec QUORUM, une requête hors de la partition impose un parcours complet avec ALLOW FILTERING, ce qui prend beacoup plus de temps. Un table cassandra est optimisé pour une seul requête, et c'est lorsqu'il n'y a pas de jointure.| redis n'est pas bien le le volume, et cassandra n'est pas ou que peu adapté pour les relations entre entités. Donc utiliser Neo4j est un bon choix car il représente directement les équipements, clients et recommendations en plus de faire de manière efficace kes recherches relationnelles  |
| 5 | Neo4j | Pour 2 sauts : Cypher = 7.390ms et SQL = 58.446ms. Pour 3 sauts : Cypher = 39.158ms et SQL = 1620.637ms. Pour "Ponceuse pour la terrasse" il y a 21 équipements trouvé sur 50 qui servent à la terasse. 337 équipement pour la terasse n'ont pas le mot "ponceuse" dans leur nom|Pour chaque saut SQL ajoute une jointure sur la table entière alors que Cypher va suivre les liens à partir des noeuds atteind. Mais la limite de Neo4j et qu'il reste limité aux mots connus et aux relations qui sont déjà présente, c'est à dire qu'il ne va pas trouver un équipement déconnecté ou sans le mot recherché. |Passer à la base vectorielle va permettre de rechercher selon le sens du mot. Et non pas les mots exacte. |
| 6 | pgvector | Le réglage maximal ef_search=320 atteint un rappel@10 de 0.829. Le MRR est de 1.0 pour les mots clef, 0.62 pour l'intention et 1.0 pour les références en recherche par mots.Il passe à 0.5, 0.64 et 0.0 en recherche vectorielle. La fusion donne respectivement 1.0, 0.88 et 0.81.| Une des limite et que la recherche vectorielle perd les références exates car elle ont peu de sens à comparer. Même avec le reglage maximal, l'index approché ne va pas depasser un rappel@10 de 0.829. Chaque recherche supplémentaire peut améliorer le rappel mais va couter plus en candidats examinés.| La recherche vectorielle complète les mots exactes mais aucune base seul ne peut couvrir toutes les opérations de LocaPro. Il faut donc assembler les bases adaptées à chaque donnée qui sera dans l'étape 7.|
| 7 | Assemblage | Cela prend 34.498ms pour une location directe de 2 articles. Pendant une panne du graphe, elle fait 7 erreurs vues par le client et 7 inchérence. Avec la location fiable aucune erreur n'est vue. Il y a 7 événements qui restent en attente et il y a 33 incohérences avant rattrapage, puis 0 aprè 205.3ms. La version fiable prend 34.185ms| Malgrès tout notre travail sur toutes ces bases il reste tout de même des limites. s'il y a une panne au milieu d'une location cela va laisser les bases en désaccord quand els effets ne seront pas mémorisés. La boite d'envoie permettra de retarder ces effet mais laissera temporairement une incohérance entre postgre et les autres bases. C'est peut être une limite mais c'est le meilleur compromis qu'on peut faire. | On a plus d'autre bases à tester. Mais même en dehors de ça on peut dire que l'assamblage de plusieurs bases permet de palier les défault de chacun. Chaque base à son usage et postrgeSQL garanti les informations en tant que source de vérité.|

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : 

**Environnement : WSL\
Processeur : AMD Ryzen 7 7730U (2.00 GHz)\
Mémoire alloués à Docker : 8G\
Clients simultanés : jusqu'à 50\
Autres programmes ouvert : VScode, Google Chrome, Docker Desktop.**

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?

**Pour garantir la lecture et la dernière écriture il faut que les ensembles lus et écrits se chevauchent. On a donc principalement (1, 3), (2, 2) et (3, 1) qui marchent. (2, 3), (3, 2) et (3, 3) fonctionne également.**
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

**QUORUM survit car il lit ou écrit 2 sur 3 copies. Donc il peut atteindre 2 noeuds quand 1 tombe en panne. Alors que ALL exige les 3 copies et échoue avec seulement 2 noeud disponible.**

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?

**PostgreSQL passe en premier parce que c'est la source de vérité. En le mettant en premier on garanti qu'en cas de refus (par exemple stock insuffisant) aucune modification ne sera faite dans les autres bases. Ecrire l'évenement dans la même transaction que la réservation parmet d'assurer "l'atomicité", c'est à dire que la réservation et l'ordre de propagation seront validés ou annulés ensemble et empechera une réservation confirmée mais jamais propagée.**

- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?

**Avec la location directe, le client verra 7 erreurs sur 20 et croira que ses réservations ont échoué alors qu'elles sont validées dans PostgreSQL (risque de double réservation). Quand le graphe revient, il y a 7 incohérences qui restent définitive. Alors qu'avec la location fiable, le client verra 0 erreur sur 20, les 7 événements s'accumuleront dans a_propager, ce qui fait 33 incohérences temporaires pendant la panne car les événements suivants ne sont pas encore propagés vers les autres bases, puis propager() les rattrape en 205.3 ms dès le retour du graphe, et le nombre d'incohérence retombe à 0.**

- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?

**Chaque effet peut être relancé sans compter deux fois : dans Redis, supprimer une fiche du cache avec DEL ne change rien si elle n'est déjà plus là, et pour le classement des locations on recalcule le total depuis la base postgreSQL avant de l'écrire avec ZADD. Sans ça, un ZINCRBY ajouterait la quantité une deuxième fois et randrait faux le classement. Dans Cassandra, l'INSERT avec la clé primaire ((client_id), reservation_id, equipement_id) réecrit simplement la même ligne au lieu d'ajouter un doublon dans l'historique. Dans Neo4j, on utilise MERGE au lieu de CREATE sur la relation A_LOUE, sinon un rejeu créerait la relation en double et fausserait les recommandations.**

- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

**La boite d'envoie va garantir la cohérence à terme (car chaque réservation validé va finir par être propagé sans perte, ni double comptage) mais pas la cohérence immédiate. Donc une recommandation dans Neo4j peut ignorer une location pendant tout le délai avant l'exécution réussie de propager(). On ne fait pas une seul transaction distribuée car ces quatre bases ne le supporte pas nativement. De plus son coût en latence et en verrous serait élevé sans parler qu'elle pourrait rendre le système bloquant (une panne de neo4j empêcherait toute nouvelle réservation dans localPro).**

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc |PostgreSQL |1 primaire + 1 à 2 réplicas synchrones |ACID (permet une cohérence forte : source de vérité, aucune surréservation) |Etape 1 : 10 locations confirmés sur 10 unités avec 50 clients simultanés. Etape 7 : transaction unique avec la boite d'envoi |
| Catalogue des équipements |MongoDB |3 noeuds (replica set) |Document atomique et attributs variables |Etapes 1 et 2 : évite les 82.1% de cases vides (18 colonnes) et les 3 jointures EAV (5.731 ms). 10/10 locations en atomique (vs 46 en naif) et 13553 lectures/s et p95 de 1.925 ms à 16 clients (0.614 ms à 1 client) |
| Panier |Redis |1 (ou 1 réplica asynchrone) |Données temporaires, pertes possibles après panne mais acceptable. Peu de latence. |Etape 3 : p95 de 1.415 ms à 16 clients et 20 794 lectures/s, adapté aux lectures/écritures rapides de données temporaires. Le panier utilise un hash avec expiration automatique (30min/1800s) + bénéficie de la rapidité en mémoire constatée sur le cache|
| Cache des fiches, équipements les plus loués |Redis |1 primaire + réplicas de lecture (données reconstructibles) |Cohérence à terme |Etape 3 : à 16 clients, p95 réduit de 2.03 ms (MongoDB) à 1.415 ms et débit augmenté de 13125 à 20794 lectures/s (tarif périmé max 10s). |
| Historique de navigation |Cassandra |3 copies (RF = 3) |Cohérence réglable avec QUORUM (2 copies sur 3), tolérance à la panne d'un noeud |Etapes 3 et 4 : évite 413Go/an en RAM Redis. 2316 écritures/s, 20 dernières pages en 3.858ms. QUORUM répond à 2 noeuds (3.798 ms) contrairement à ALL. |
| Recommandations |Neo4j |1 primaire + réplicas de lecture |Cohérence à terme, découplé des réservations |Etapes 5 et 7 : à 3 sauts, 39.158 ms en Cypher contre 1 620.637ms en SQL. Avec la boîte d'envoi, une panne du graphe donne 0 erreur client et 7 événements rattrapés en 205.3 ms. |
| Recherche (mots et sens) |PostgreSQL + pgvector |1 primaire + réplicas de lecture |Recherche exacte sur les mots et index HNSW approché pour le sens |Etapes 5 et 6 : corrige les 337 équipements introuvables par le nom. La fusion atteint un MRR de 1.0 (mots clés), 0.88 (intention, vs 0.62 en mots) et 0.81 (références vs 0.0 en sens), avec rappel@10 de 0.829 (ef_search = 320). |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**

**Avec 100x plus d'utilisateur, ce qui casserait en premier serait postgreSQL, plus précisement son noeud primaire en écriture. Ceci parce que toutes les réservations passe obligatoirement par lui. Avec ce nombre d'utilisateur la conflits de verrous sur les équipements les plus demandés et le débit d'écriture vont saturer la base. De plus avec l'appel direct de propager() dans chaque louer_fiable() (34.185ms par location) cela multiplierait les accès concurent à "a_propager".**