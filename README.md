# pg_vector

Projeto para trabalhar com vetores e embeddings no PostgreSQL utilizando a extensão pgvector.

## 📋 Sobre o Projeto

Este projeto fornece ferramentas e exemplos para trabalhar com busca vetorial no PostgreSQL usando a extensão pgvector. Ideal para aplicações de IA, busca semântica, sistemas de recomendação e análise de similaridade.

## ✨ Características

- Integração com PostgreSQL e pgvector
- Suporte para armazenamento de embeddings
- Busca por similaridade (similarity search)
- Operações vetoriais eficientes
- Exemplos práticos de uso

## 📦 Requisitos

- PostgreSQL 12 ou superior
- Extensão pgvector instalada
- Python 3.8+ (para scripts de exemplo)

## 🚀 Instalação

### 1. Instalar PostgreSQL

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib

# macOS
brew install postgresql
```

### 2. Instalar a extensão pgvector

```bash
# Clone o repositório pgvector
git clone --branch v0.5.1 https://github.com/pgvector/pgvector.git
cd pgvector

# Compile e instale
make
sudo make install
```

### 3. Habilitar a extensão no banco de dados

```sql
CREATE EXTENSION vector;
```

## 💡 Uso Básico

### Criar uma tabela com vetores

```sql
CREATE TABLE items (
  id bigserial PRIMARY KEY,
  embedding vector(1536)
);
```

### Inserir vetores

```sql
INSERT INTO items (embedding) VALUES ('[1,2,3]');
```

### Buscar por similaridade

```sql
-- Busca usando distância L2 (Euclidiana)
SELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;

-- Busca usando produto interno (Inner Product)
SELECT * FROM items ORDER BY embedding <#> '[3,1,2]' LIMIT 5;

-- Busca usando similaridade de cosseno
SELECT * FROM items ORDER BY embedding <=> '[3,1,2]' LIMIT 5;
```

### Criar índice para melhor performance

```sql
-- Índice IVFFlat
CREATE INDEX ON items USING ivfflat (embedding vector_l2_ops) WITH (lists = 100);

-- Índice HNSW (mais rápido, mas usa mais memória)
CREATE INDEX ON items USING hnsw (embedding vector_l2_ops);
```

## 📊 Operadores de Distância

| Operador | Descrição | Operador de Índice |
|----------|-----------|-------------------|
| `<->` | Distância L2 (Euclidiana) | `vector_l2_ops` |
| `<#>` | Produto interno negativo | `vector_ip_ops` |
| `<=>` | Distância de cosseno | `vector_cosine_ops` |

## 🔧 Exemplos de Uso

### Exemplo com OpenAI Embeddings

```python
import openai
import psycopg2

# Gerar embedding
response = openai.Embedding.create(
    input="Texto de exemplo",
    model="text-embedding-ada-002"
)
embedding = response['data'][0]['embedding']

# Salvar no banco
conn = psycopg2.connect("dbname=mydb user=myuser")
cur = conn.cursor()
cur.execute("INSERT INTO items (embedding) VALUES (%s)", (embedding,))
conn.commit()
```

### Busca Semântica

```python
# Buscar itens similares
query_embedding = [0.1, 0.2, 0.3, ...]
cur.execute("""
    SELECT id, content,
           embedding <=> %s as distance
    FROM items
    ORDER BY distance
    LIMIT 5
""", (query_embedding,))

results = cur.fetchall()
```

## ⚙️ Configuração

### Otimizações do PostgreSQL para pgvector

```sql
-- Aumentar memória para construção de índice
SET maintenance_work_mem = '2GB';

-- Aumentar cache
SET shared_buffers = '4GB';

-- Paralelismo para queries
SET max_parallel_workers_per_gather = 4;
```

## 📚 Estrutura do Projeto

```
pg_vector/
├── README.md           # Este arquivo
├── examples/           # Exemplos de uso
├── scripts/            # Scripts utilitários
├── sql/                # Schemas e migrations SQL
└── tests/              # Testes
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🔗 Links Úteis

- [Documentação oficial do pgvector](https://github.com/pgvector/pgvector)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings)

## 📧 Contato

Para dúvidas e sugestões, abra uma issue no repositório.

---

Desenvolvido com ❤️ para a comunidade
