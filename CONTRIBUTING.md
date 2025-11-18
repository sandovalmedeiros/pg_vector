# Guia de Contribuição

Obrigado por considerar contribuir para o projeto pg_vector! 🎉

## Como Contribuir

### Reportando Bugs

Se você encontrou um bug, por favor abra uma issue incluindo:

- Descrição clara do problema
- Passos para reproduzir
- Comportamento esperado vs. comportamento atual
- Versão do PostgreSQL e pgvector
- Sistema operacional

### Sugerindo Melhorias

Sugestões de melhorias são bem-vindas! Ao abrir uma issue de feature request, inclua:

- Descrição clara da funcionalidade desejada
- Caso de uso que justifica a feature
- Exemplos de como a feature seria utilizada

### Pull Requests

1. **Fork o repositório** e crie sua branch a partir de `main`:
   ```bash
   git checkout -b feature/minha-feature
   ```

2. **Faça suas alterações** seguindo os padrões do projeto:
   - Código limpo e bem documentado
   - Comentários em português
   - Testes quando aplicável

3. **Teste suas alterações** antes de submeter:
   - Verifique se o código funciona conforme esperado
   - Execute os testes existentes
   - Adicione novos testes se necessário

4. **Commit suas mudanças** com mensagens descritivas:
   ```bash
   git commit -m "Adiciona funcionalidade X que resolve Y"
   ```

5. **Push para sua branch**:
   ```bash
   git push origin feature/minha-feature
   ```

6. **Abra um Pull Request** incluindo:
   - Descrição clara das mudanças
   - Referência a issues relacionadas
   - Screenshots ou exemplos se aplicável

## Padrões de Código

### SQL

```sql
-- Use nomes descritivos em snake_case
CREATE TABLE user_embeddings (
    id bigserial PRIMARY KEY,
    user_id integer NOT NULL,
    embedding vector(1536),
    created_at timestamp DEFAULT NOW()
);

-- Índices bem comentados
CREATE INDEX idx_user_embeddings_vector
    ON user_embeddings
    USING ivfflat (embedding vector_l2_ops)
    WITH (lists = 100);
```

### Python

```python
# Use type hints
def calculate_similarity(embedding1: list[float], embedding2: list[float]) -> float:
    """
    Calcula a similaridade de cosseno entre dois embeddings.

    Args:
        embedding1: Primeiro vetor de embedding
        embedding2: Segundo vetor de embedding

    Returns:
        Valor de similaridade entre 0 e 1
    """
    # Implementação
    pass
```

## Estrutura de Commits

Use prefixos para categorizar commits:

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Mudanças na documentação
- `style:` Formatação, ponto e vírgula, etc
- `refactor:` Refatoração de código
- `test:` Adição ou modificação de testes
- `chore:` Tarefas de manutenção

Exemplos:
```
feat: adiciona suporte para índices HNSW
fix: corrige erro na busca por similaridade de cosseno
docs: atualiza exemplos no README
```

## Processo de Review

1. Pelo menos um mantenedor deve revisar o PR
2. Todos os testes devem passar
3. O código deve seguir os padrões estabelecidos
4. A documentação deve ser atualizada se necessário

## Código de Conduta

- Seja respeitoso e inclusivo
- Aceite críticas construtivas
- Foque no que é melhor para a comunidade
- Mostre empatia com outros membros

## Dúvidas?

Se você tiver alguma dúvida sobre como contribuir, sinta-se à vontade para:

- Abrir uma issue com a tag `question`
- Entrar em contato com os mantenedores

---

Agradecemos suas contribuições! 🚀
