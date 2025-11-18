# Exemplos Práticos de Uso do pgvector

Este documento contém exemplos práticos e casos de uso reais do pgvector.

## 📑 Índice

1. [Setup Inicial](#setup-inicial)
2. [Operações Básicas](#operações-básicas)
3. [Busca Semântica](#busca-semântica)
4. [Índices e Performance](#índices-e-performance)
5. [Casos de Uso Reais](#casos-de-uso-reais)

## Setup Inicial

### Criar banco de dados e habilitar extensão

```sql
-- Criar banco de dados
CREATE DATABASE vector_db;

-- Conectar ao banco
\c vector_db

-- Habilitar extensão
CREATE EXTENSION vector;

-- Verificar versão
SELECT * FROM pg_extension WHERE extname = 'vector';
```

## Operações Básicas

### 1. Armazenamento de Embeddings de Documentos

```sql
-- Criar tabela para documentos
CREATE TABLE documents (
    id bigserial PRIMARY KEY,
    title text NOT NULL,
    content text NOT NULL,
    embedding vector(1536), -- Dimensão do OpenAI ada-002
    created_at timestamp DEFAULT NOW()
);

-- Inserir documento com embedding
INSERT INTO documents (title, content, embedding)
VALUES (
    'Introdução ao PostgreSQL',
    'PostgreSQL é um banco de dados relacional open source...',
    '[0.1, 0.2, 0.3, ...]'::vector
);
```

### 2. Armazenamento de Perfis de Usuário

```sql
-- Criar tabela para perfis
CREATE TABLE user_profiles (
    user_id bigint PRIMARY KEY,
    username text NOT NULL,
    bio text,
    interests_embedding vector(768), -- Dimensão menor
    preferences_embedding vector(768),
    created_at timestamp DEFAULT NOW()
);

-- Inserir perfil
INSERT INTO user_profiles (user_id, username, bio, interests_embedding)
VALUES (
    1,
    'joao_silva',
    'Desenvolvedor apaixonado por IA',
    '[0.5, 0.3, 0.8, ...]'::vector
);
```

## Busca Semântica

### 1. Buscar Documentos Similares

```sql
-- Buscar os 5 documentos mais similares usando distância L2
SELECT
    id,
    title,
    content,
    embedding <-> '[0.1, 0.2, 0.3, ...]'::vector AS distance
FROM documents
ORDER BY embedding <-> '[0.1, 0.2, 0.3, ...]'::vector
LIMIT 5;
```

### 2. Buscar com Filtros

```sql
-- Buscar documentos similares criados nos últimos 7 dias
SELECT
    id,
    title,
    embedding <=> '[0.1, 0.2, 0.3, ...]'::vector AS similarity
FROM documents
WHERE created_at >= NOW() - INTERVAL '7 days'
ORDER BY embedding <=> '[0.1, 0.2, 0.3, ...]'::vector
LIMIT 10;
```

### 3. Buscar com Threshold de Similaridade

```sql
-- Retornar apenas resultados com distância menor que 0.5
SELECT
    id,
    title,
    embedding <-> '[0.1, 0.2, 0.3, ...]'::vector AS distance
FROM documents
WHERE embedding <-> '[0.1, 0.2, 0.3, ...]'::vector < 0.5
ORDER BY distance
LIMIT 20;
```

## Índices e Performance

### 1. Criar Índice IVFFlat

```sql
-- Índice básico IVFFlat (bom para datasets médios)
CREATE INDEX ON documents
USING ivfflat (embedding vector_l2_ops)
WITH (lists = 100);

-- Regra geral: lists = rows / 1000 para datasets < 1M
-- Para 100K registros: lists = 100
-- Para 1M registros: lists = 1000
```

### 2. Criar Índice HNSW

```sql
-- Índice HNSW (melhor performance, mais memória)
CREATE INDEX ON documents
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- Parâmetros:
-- m: número de conexões (default: 16, range: 2-100)
-- ef_construction: tamanho da lista durante construção (default: 64)
```

### 3. Otimização de Queries

```sql
-- Configurar parâmetros de query para IVFFlat
SET ivfflat.probes = 10; -- Aumenta precisão (default: 1)

-- Configurar parâmetros de query para HNSW
SET hnsw.ef_search = 40; -- Aumenta precisão (default: 40)
```

### 4. Analisar Performance

```sql
-- Verificar uso do índice
EXPLAIN ANALYZE
SELECT id, title
FROM documents
ORDER BY embedding <-> '[0.1, 0.2, 0.3, ...]'::vector
LIMIT 5;

-- Estatísticas do índice
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE indexname LIKE '%embedding%';
```

## Casos de Uso Reais

### 1. Sistema de Recomendação de Produtos

```sql
-- Criar tabela de produtos
CREATE TABLE products (
    id bigserial PRIMARY KEY,
    name text NOT NULL,
    description text,
    category text,
    price decimal(10,2),
    image_embedding vector(512), -- Embedding da imagem
    text_embedding vector(1536)   -- Embedding da descrição
);

-- Criar índice
CREATE INDEX ON products
USING hnsw (text_embedding vector_cosine_ops);

-- Recomendar produtos similares
SELECT
    p.id,
    p.name,
    p.price,
    p.text_embedding <=> (
        SELECT text_embedding
        FROM products
        WHERE id = 123
    ) AS similarity
FROM products p
WHERE p.id != 123
ORDER BY similarity
LIMIT 10;
```

### 2. Busca Semântica em Base de Conhecimento

```sql
-- Criar tabela de artigos
CREATE TABLE knowledge_base (
    id bigserial PRIMARY KEY,
    title text NOT NULL,
    content text NOT NULL,
    category text,
    tags text[],
    embedding vector(1536),
    views integer DEFAULT 0,
    created_at timestamp DEFAULT NOW()
);

-- Criar índice
CREATE INDEX ON knowledge_base
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Buscar artigos relevantes com boost por popularidade
WITH semantic_search AS (
    SELECT
        id,
        title,
        content,
        category,
        views,
        1 - (embedding <=> '[0.1, 0.2, ...]'::vector) AS similarity
    FROM knowledge_base
    ORDER BY embedding <=> '[0.1, 0.2, ...]'::vector
    LIMIT 50
)
SELECT
    id,
    title,
    category,
    similarity,
    views,
    (similarity * 0.7 + (views::float / 10000) * 0.3) AS final_score
FROM semantic_search
ORDER BY final_score DESC
LIMIT 10;
```

### 3. Detecção de Duplicatas

```sql
-- Encontrar documentos potencialmente duplicados
SELECT
    d1.id AS doc1_id,
    d2.id AS doc2_id,
    d1.title AS doc1_title,
    d2.title AS doc2_title,
    d1.embedding <-> d2.embedding AS distance
FROM documents d1
CROSS JOIN documents d2
WHERE d1.id < d2.id
    AND d1.embedding <-> d2.embedding < 0.1 -- Muito similares
ORDER BY distance
LIMIT 20;
```

### 4. Clustering de Usuários

```sql
-- Encontrar usuários com interesses similares
SELECT
    u1.user_id AS user1,
    u2.user_id AS user2,
    u1.username AS username1,
    u2.username AS username2,
    1 - (u1.interests_embedding <=> u2.interests_embedding) AS similarity
FROM user_profiles u1
CROSS JOIN user_profiles u2
WHERE u1.user_id < u2.user_id
    AND u1.interests_embedding <=> u2.interests_embedding < 0.3
ORDER BY similarity DESC
LIMIT 50;
```

### 5. Sistema de Q&A (Perguntas e Respostas)

```sql
-- Criar tabela de perguntas e respostas
CREATE TABLE qa_pairs (
    id bigserial PRIMARY KEY,
    question text NOT NULL,
    answer text NOT NULL,
    question_embedding vector(1536),
    category text,
    helpful_count integer DEFAULT 0,
    created_at timestamp DEFAULT NOW()
);

-- Criar índice
CREATE INDEX ON qa_pairs
USING hnsw (question_embedding vector_cosine_ops);

-- Buscar resposta para pergunta do usuário
SELECT
    question,
    answer,
    1 - (question_embedding <=> '[...]'::vector) AS similarity,
    helpful_count
FROM qa_pairs
WHERE category = 'technical' -- Filtro opcional
ORDER BY question_embedding <=> '[...]'::vector
LIMIT 3;
```

## Manutenção e Monitoramento

### Vacuum e Analyze

```sql
-- Atualizar estatísticas
ANALYZE documents;

-- Limpar espaço
VACUUM documents;

-- Vacuum full (mais agressivo)
VACUUM FULL documents;
```

### Monitorar Tamanho

```sql
-- Tamanho da tabela
SELECT
    pg_size_pretty(pg_total_relation_size('documents')) AS total_size,
    pg_size_pretty(pg_relation_size('documents')) AS table_size,
    pg_size_pretty(pg_indexes_size('documents')) AS indexes_size;
```

### Rebuild de Índices

```sql
-- Recriar índice para melhorar performance
REINDEX INDEX CONCURRENTLY documents_embedding_idx;
```

## Dicas de Performance

1. **Dimensionalidade**: Use o menor número de dimensões possível
2. **Normalização**: Normalize vetores antes de armazenar
3. **Batch Insert**: Use COPY ou INSERT múltiplos para grandes volumes
4. **Índices**: Escolha o tipo certo (IVFFlat vs HNSW)
5. **Probes/ef_search**: Ajuste para balance entre precisão e velocidade
6. **Filtragem**: Aplique filtros WHERE antes da ordenação vetorial quando possível

---

Para mais exemplos, consulte a documentação oficial do pgvector.
