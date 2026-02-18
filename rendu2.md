
## Étape 1 : Terminal de Julian Thorne
J’ai cherché quel terminal était assigné à Julian Thorne dans la table `terminal_registry`.  
Le résultat indique qu’il utilise le terminal **WS-NY-042**, situé au 40e étage.
```sql
SELECT *
FROM terminal_registry
WHERE assigned_trader = 'Julian Thorne';
```

## Étape 2 : Aperçu des transactions du marché 
J’ai commencé par afficher un échantillon des transactions du marché afin de comprendre le format des données.
Cette étape s’est révélée trop générale et n’a pas permis d’identifier une anomalie précise.
```sql
SELECT *
FROM market_trades
LIMIT 10;
```
## Étape 3 : Recherche d un probleme dans les transactions du marché
Après l’aperçu général, j’ai cherché une transaction impossible, où l’horodatage d’exécution est antérieur à celui de réception.
```sql
SELECT *
FROM market_trades
WHERE execution_ts < received_ts;
```
# Résultat :
Une seule transaction correspond à ce critère.
Cette transaction est considérée comme l’événement anormal (le krach).

## Étape 4 : Exploration des transactions des courtiers 
Les transactions du marché étant trop larges, j’ai analysé la table broker_trades qui contient les opérations des courtiers.
On observe plusieurs transactions réalisées par le broker BRK-999, dont certaines partagent le même horodatage, ce qui peut indiquer une activité inhabituelle.
```sql
SELECT *
FROM broker_trades
LIMIT 10;
```
# Résultat :
Le terminal identifié est WS-NY-042.

## Étape 5 : Analyse temporelle des transactions des courtiers
J’ai ensuite observé l’ordre et l’horodatage des transactions pour vérifier s’il existait des incohérences ou des opérations exécutées simultanément.
```sql
SELECT *
FROM broker_trades
ORDER BY timestamp;
```
# Résultat :
Plusieurs transactions ont lieu au même moment, ce qui peut indiquer une activité inhabituelle.
## Étape 6 : Analyse des sorties du parking
Après avoir observé une activité suspecte côté trading, j’ai consulté les journaux du parking pour examiner les entrées et sorties de véhicules.
```sql
SELECT *
FROM parking_logs
LIMIT 10;
```
# Résultat :
Plusieurs sorties sont enregistrées autour de la période de l’événement.

## Étape 7 : Repérage des sorties après l’événement

J’ai ensuite classé les sorties du parking par ordre chronologique afin de repérer des départs juste après l’événement.
```sql
SELECT *
FROM parking_logs
ORDER BY exit_ts;
```
# Résultat :
Certaines sorties ont lieu peu de temps après le krach.

## Étape 8 : Identification du véhicule suspect

Enfin, j’ai filtré les journaux du parking pour identifier un véhicule entré au moins trois jours avant l’événement et sorti moins de dix minutes après.
```sql
SELECT *
FROM parking_logs
WHERE entry_ts < '2025-11-18'
AND exit_ts BETWEEN '2025-11-20 09:42:00' AND '2025-11-20 09:52:00';
```
# Résultat :
Un seul véhicule correspond à ces critères : la plaque K42-998.

## Conclusion

L’enquête montre que la transaction impossible provient du terminal WS-NY-042, utilisé par Julian Thorne.
L’analyse du parking révèle qu’un véhicule, immatriculé K42-998, est entré plusieurs jours avant l’événement et est sorti juste après, ce qui indique une fuite préparée.