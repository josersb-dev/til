## Busca rápida — o que chega no banco

**Endpoint:** `GET /busca?termo=...`  
**Código:** `InicioController::busca()`  

Para cada termo, o Laravel dispara **5 blocos**. Em cada bloco, `paginate(10)` = **1 `COUNT(*)` + 1 `SELECT ... LIMIT 10`**.

Placeholders: `:org` = organização do usuário logado · `:termo` = texto digitado · `:numero` = só dígitos do termo (`somenteNumeros`).

---

### 1) Atendidos

```sql
-- COUNT (paginação)
SELECT COUNT(*)
FROM pessoa
INNER JOIN pessoa_papel
  ON pessoa.id = pessoa_papel.pessoa_id
 AND pessoa_papel.chave = 'ATD'
 AND pessoa_papel.excluido = 0
WHERE pessoa.excluido = 0
  AND pessoa.organizacao_id = :org
  AND (
        pessoa.nome LIKE CONCAT('%', :termo, '%')
     OR LPAD(pessoa.cpf, 11, '0') = :numero
     OR pessoa.cnpj = :numero
     OR pessoa.matricula = :numero
  );

-- DADOS (página)
SELECT pessoa.id, pessoa.nome, pessoa.cpf, pessoa.cnpj, pessoa.tipo, pessoa.matricula
FROM pessoa
INNER JOIN pessoa_papel
  ON pessoa.id = pessoa_papel.pessoa_id
 AND pessoa_papel.chave = 'ATD'
 AND pessoa_papel.excluido = 0
WHERE pessoa.excluido = 0
  AND pessoa.organizacao_id = :org
  AND (
        pessoa.nome LIKE CONCAT('%', :termo, '%')
     OR LPAD(pessoa.cpf, 11, '0') = :numero
     OR pessoa.cnpj = :numero
     OR pessoa.matricula = :numero
  )
ORDER BY pessoa.nome
LIMIT 10 OFFSET :offset;
```

**Nota pro DBA:** o join de `pessoa_papel` **não** filtra `ativo = 1`. Atendido inativo (papel ATD ainda na base) entra.

---

### 2) Pessoas (sem papel ATD ativo)

```sql
SELECT pessoa.id, pessoa.nome, pessoa.cpf, pessoa.cnpj, pessoa.tipo
FROM pessoa
WHERE pessoa.excluido = 0
  AND pessoa.organizacao_id = :org
  AND NOT EXISTS (
        SELECT 1
        FROM pessoa_papel
        WHERE pessoa_papel.pessoa_id = pessoa.id
          AND pessoa_papel.chave = 'ATD'
          AND pessoa_papel.ativo = 1
          -- + scopes padrão do model (excluido etc.)
  )
  AND (
        pessoa.nome LIKE CONCAT('%', :termo, '%')
     OR LPAD(pessoa.cpf, 11, '0') = :numero
     OR pessoa.cnpj = :numero
  )
ORDER BY pessoa.nome
LIMIT 10 OFFSET :offset;
-- + COUNT equivalente
```

---

### 3) Projetos

```sql
SELECT projeto.id, projeto.nome, projeto.fase, projeto.status
FROM projeto
WHERE projeto.excluido = 0
  AND projeto.organizacao_id = :org
  AND projeto.nome LIKE CONCAT('%', :termo, '%')
  AND projeto.status = 'EXE'
ORDER BY projeto.nome
LIMIT 10 OFFSET :offset;
-- + COUNT
```

---

### 4) Grupos

```sql
SELECT grupo.id, grupo.nome, grupo.projeto_id
FROM grupo
INNER JOIN projeto ON grupo.projeto_id = projeto.id
WHERE grupo.excluido = 0
  AND grupo.organizacao_id = :org
  AND projeto.status = 'EXE'
  AND projeto.excluido = 0
  AND projeto.data_final > CURDATE()   -- data do servidor no request
  AND grupo.inativo = 0
  AND grupo.nome LIKE CONCAT('%', :termo, '%')
ORDER BY grupo.nome
LIMIT 10 OFFSET :offset;
-- + COUNT

-- depois (eager load), IN dos projeto_id da página:
SELECT id, nome, data_inicial, data_final
FROM projeto
WHERE id IN (...);
```

---

### 5) Atividades

```sql
SELECT atividade.id, atividade.nome, atividade.projeto_id, atividade.grupo_id,
       atividade.data_inicio, atividade.data_fim, atividade.data_fechamento, atividade.inativo
FROM atividade
WHERE atividade.excluido = 0
  AND atividade.organizacao_id = :org
  AND atividade.inativo = 0                    -- scope ativas()
  AND atividade.data_inicio <= CURDATE()       -- emExecucao()
  AND atividade.data_fim   >= CURDATE()        -- emExecucao()
  AND atividade.data_fim    > CURDATE()        -- filtro extra no controller (redundante com >=)
  AND atividade.nome LIKE CONCAT('%', :termo, '%')
ORDER BY atividade.nome
LIMIT 10 OFFSET :offset;
-- + COUNT

-- eager loads:
SELECT id, nome FROM projeto WHERE id IN (...);
SELECT id, nome FROM grupo   WHERE id IN (...);
```

---

## Exemplo concreto

Usuário digita `Maria`, org `42`:

```text
:termo  = 'Maria'
:numero = ''          -- sem dígitos; CPF/CNPJ/matrícula não batem
:org    = 42
```

Rodam ~**10–13 queries** no request (5× COUNT+SELECT, + 1–3 do `with` de grupo/atividade).

Se digitar `123.456.789-01`:

```text
:termo  = '123.456.789-01'
:numero = '12345678901'
```

Aí o `LPAD(cpf, 11, 0) = '12345678901'` pode achar o atendido mesmo com CPF sem zero à esquerda.

---

## O que o DBA SR. ERTON costuma olhar

| Ponto | Impacto |
|---|---|
| `LIKE '%termo%'` em `nome` | não usa índice bem |
| `LPAD(cpf, 11, 0) = :numero` | função na coluna → full scan em `cpf` |
| 5 `COUNT` + 5 `SELECT` por busca | custo fixo alto |
| Sem filtro `ativo` no atendido | inclui inativos na aba Atendidos |

Código-fonte: `app/Http/Controllers/Externo/InicioController.php` método `busca()` (~linha 367).
