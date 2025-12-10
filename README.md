# Desafio3 - Curso Análise de dados Neo4J

# Analisando Dados de Redes Sociais com Base em Consultas de Grafo

O objetivo do desafio é apresentar os principais conceitos adquiridos ao longo do curso.

## Base de dados
O desafio deixou livre a escolha da base de dados. 
Para este desafio, optei a base de dados "Instagram Data", disponível no Kaggle. (Clique aqui)[https://www.kaggle.com/datasets/amirmotefaker/instagram-data] para visitar o site da base de dados, se preferi você pode baixar o arquivo instagram_data.csv.

## Importação dos dados e criação de nós de Posts
Os dados são importados a partir do arquivo csv armazenado no Google Drive, é gerado o id com número aleatório e as colunas do arquivo são transformados em atributos no nó criado como Posts.
``` Cypher
LOAD CSV WITH HEADERS FROM  'https://drive.google.com/uc?id=1qs9M8uDe588g4v_PNPH_Z1EbkapRKm84&export=download' AS row
WITH row, randomUUID() AS uuid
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
    p.caption = row.Caption,
    p.hashtags = row.Hashtags;
```
## Criar índice para Posts
``` Cypher
CREATE INDEX post_id_index IF NOT EXISTS
FOR (p:Post)
ON (p.id);
```

## Criar nós de Hashtags
É utilizado o atributo hashtags do nó Post para criar o nó Hashtags. O atributo de cada nó é dividido em tags e utiliza o mecanismo UNWIND para expandi e criar o nó. Na última linha é criado o relacionamento.
``` Cypher
MATCH (p:Post)
WITH p, split(p.hashtags, '�') AS tags
UNWIND tags AS tag
WITH p, trim(tag) AS tagName
WHERE tagName <> ''
MERGE (h:Hashtag {name: tagName})
MERGE (p)-[:HAS_HASHTAG]->(h);
```

## Criar índice para Hashtags
``` Cypher
CREATE FULLTEXT INDEX hashtag_fulltext IF NOT EXISTS
FOR (h:Hashtag)
ON EACH [h.name];
```

## Verificar se os índices foram criados
``` Cypher
SHOW INDEXES;
```


## Análise de dados

### Quais posts mais usam certas hashtags?
``` Cypher
MATCH (p:Post)-[:HAS_HASHTAG]->(h:Hashtag)
WITH p, collect(h.name) AS hashtags, count(h) AS totalTags
ORDER BY totalTags DESC
RETURN p.id AS postId, totalTags, hashtags
LIMIT 20;
```
<img width="1075" height="640" alt="image" src="https://github.com/user-attachments/assets/2a6fb04a-92c6-412c-be88-693c86f32d9d" />


### Quais hashtags mais usadas?
``` Cypher
MATCH (:Post)-[:HAS_HASHTAG]->(h:Hashtag)
RETURN h.name AS hashtag, count(*) AS usageCount
ORDER BY usageCount DESC
LIMIT 20;
```
<img width="1054" height="621" alt="image" src="https://github.com/user-attachments/assets/686a6be4-82b2-4f6c-9d51-498d46962e7e" />


### Quais as hashtags menos frequentes?
``` Cypher
MATCH (:Post)-[:HAS_HASHTAG]->(h:Hashtag)
RETURN h.name AS hashtag, count(*) AS usageCount
ORDER BY usageCount ASC
LIMIT 20;
```
<img width="1082" height="685" alt="image" src="https://github.com/user-attachments/assets/a209a519-ea4a-4772-bbc1-4b0142ecf3ab" />

