## SQL

les quatre personnes de références pour explorer la mise de données dans sql

https://fr.wikipedia.org/wiki/Beth_Gal%C3%AD
https://fr.wikipedia.org/wiki/Thomas_Andrews
https://fr.wikipedia.org/wiki/Salima_Naji
https://fr.wikipedia.org/wiki/Eug%C3%A8ne_Flanneau



## DBpedia

Sur : https://fr.dbpedia.org/page/Architecte

https://fr.dbpedia.org/sparql


Chercher une liste de personne :

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?s
WHERE { 
?s dbo:knownFor <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person.
  }
``` 
Sur cette requête il y en a plus :

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT (COUNT(*) as ?effectif)
WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person.
  }
``` 
En utilisant la propriété "occupation", je recherche les dates de naissances :

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?s ?birthDate
WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person;
    dbo:birthDate  ?birthDate.
  }
```
Les citoyennetés des personnes : 
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?s ?citizenship
WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person;
    dbo:citizenship  ?citizenship.
  }
```
Leur nationnalité : 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?s ?nationality
WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person;
    dbo:nationality  ?nationality.
  }
```
Nationnalité et année : 

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?s ?nationality ?birthYear
WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person;
    dbo:nationality  ?nationality;
    dbo:birthDate  ?birthDate. 
BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)}
```
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?s ?nationality
WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person;
    dbo:nationality  ?nationality.
  }
```
Différentes propriétés : 
```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT DISTINCT ?p (count(*) as ?eff)

WHERE { 
?s dbo:occupation <http://fr.dbpedia.org/resource/Architecte> .
  ?s a dbo:Person;
    ?p ?o.
  }
group by ?p
order by desc( ?eff)
```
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