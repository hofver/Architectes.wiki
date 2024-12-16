## DBeaver

Pour la table importée de DBpedia _nationalité et année_, je fais le ménage dans les résultats obtenus avec cette requête : 
```
SELECT REPLACE (nationality, 'http://fr.dbpedia.org/resource/','')
FROM nationnalité_et_année 
LIMIT 500;
```

Ensuite, j'essaie de regrouper les nationalités par groupe : (elle ne marche pas et me donne que la finlande)
```
WITH tp1 AS
(SELECT REPLACE (nationality, 'http://fr.dbpedia.org/resource/','') AS nationality
FROM nationnalité_et_année)
SELECT nationality, COUNT (*) AS effectif
FROM tp1;
```
Celle-ci marche: 
```
WITH tp1 AS
(SELECT REPLACE (nationality, 'http://fr.dbpedia.org/resource/','') AS nationality
FROM nationnalité_et_année)
SELECT nationality, COUNT (*) AS effectif
FROM tp1
GROUP BY nationality
ORDER BY effectif DESC;
```