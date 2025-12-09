# Desafio3 - Curso Análise de dados Neo4J

# Analisando Dados de Redes Sociais com Base em Consultas de Grafo

O objetivo do desafio é apresentar os principais conceitos adquiridos ao longo do curso.

## Base de dados
O desafio deixou livre a escolha da base de dados. 
Para este desafio, optei a base de dados "Instagram Data", disponível no Kaggle. (Clique aqui)[https://www.kaggle.com/datasets/amirmotefaker/instagram-data] para visitar o site da base de dados, se preferi você pode baixar o arquivo instagram_data.csv.

## Importando os dados
```Cypher
LOAD CSV WITH HEADERS FROM 'file:///instagram_data.csv' AS row
WITH row, apoc.create.uuid() AS uuid
MERGE (p:Post {id: uuid})
SET p.impressions = toInteger(row.Impressions),
    p.from_home = toInteger(row.`From Home`),
    p.from_hashtags = toInteger(row.`From Hashtags`),
    p.from_explore = toInteger(row.`From Explore`),
    p.from_other = toInteger(row.`From Other`),
    p.saves = toInteger(row.Saves),
    p.comments = toInteger(row.Comments),
    p.shares = toInteger(row.Shares),
    p.likes = toInteger(row.Likes),
    p.profile_visits = toInteger(row.`Profile Visits`),
    p.follows = toInteger(row.Follows),
    p.caption = row.Caption;
```

