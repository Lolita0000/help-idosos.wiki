## Modelagem: GET /api/users/{id}

-Responsável: Letícia Rodrigues de Souza

**Técnica:** Particionamento de Equivalência

O endpoint recebe um `id` como parâmetro de rota. As partições são definidas pela existência do usuário no banco de dados.

### Partições de Equivalência — ID do Usuário

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | ID não cadastrado no banco de dados | 404 Not Found |
| P2 | ID existente | ID de usuário presente no banco de dados | 200 OK |

### Casos de Teste

**CT-01 — Partição P2: ID existente**

Parâmetro de rota: `id = 1`

Resultado esperado: Usuário retornado com sucesso — 200 OK

---

**CT-02 — Partição P1: ID inexistente**

Parâmetro de rota: `id = 99999`

Resultado esperado: 404 Not Found — Usuário não encontrado

---

## Documentação da API — Busca de Usuário por ID

### Endpoint
`GET /api/users/{id}`

### Descrição
Responsável por retornar os dados de um usuário a partir do seu ID. Caso o usuário não seja encontrado, retorna 404.

### Requisição

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Parâmetros de Rota**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| id | int | Sim | ID do usuário a ser consultado |

### Respostas

**200 — Usuário encontrado com sucesso**

```json
{
  "id": 1,
  "name": "Maria Teste",
  "email": "maria@email.com",
  "createdAt": "2026-06-17T22:35:44.625977"
}
```

**404 — Usuário não encontrado**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "traceId": "00-792a7bf3f922f59827c95571968c51a1-041a6fd868f27ae0-00"
}
```

---

## Implementação no Postman: GET /api/users/{id}

### Pré-requisitos

- API rodando em `http://localhost:5281`
- Usuário com ID `1` presente no banco
- Postman instalado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)
4. Criar request **TC-01 - Buscar usuário existente:**
   - Método: `GET`
   - URL: `{{baseUrl}}/api/users/1`
   - Body: nenhum
   - Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
5. Criar request **TC-02 - Buscar usuário inexistente:**
   - Método: `GET`
   - URL: `{{baseUrl}}/api/users/99999`
   - Body: nenhum
   - Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo
6. Selecionar o environment **Elo de Cuidado** e executar as duas requests

### Script - TC-01

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém ID do usuário", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("id");
});

pm.test("Resposta contém nome do usuário", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("name");
});
```

### Script - TC-02

```javascript
pm.test("Status code deve ser 404 para ID inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

## Relatório de Execução de Testes — GET /api/users/{id}

### Endpoint testado
`GET /api/users/{id}`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5281 |
| Data de execução | 17/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Busca com ID existente**

Resultado esperado: 200 — Usuário retornado com sucesso

Resultado obtido: 200 — Usuário retornado com sucesso

Status: Aprovado

[IMAGEM TC-01]

---

**CT-02 — Busca com ID inexistente**

Resultado esperado: 404 — Usuário não encontrado

Resultado obtido: 404 — Usuário não encontrado

Status: Aprovado

[IMAGEM TC-02]

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

## Evidências:

- Teste válido (ID existente):

<img width="1592" height="998" alt="image" src="https://github.com/user-attachments/assets/71264cf1-0284-4eb7-bc45-d4a1bce67661" />

- Teste inválido (ID inexistente):

<img width="1587" height="985" alt="image" src="https://github.com/user-attachments/assets/5fbec815-ee0f-45af-a24a-3047b0cb9a6c" />

### Conclusão

Os testes executados utilizando o Postman confirmaram o comportamento esperado do endpoint `GET /api/users/{id}`. O CT-01 retornou corretamente os dados do usuário com status 200 OK. O CT-02 confirmou que o endpoint retorna 404 Not Found quando o ID informado não existe no banco de dados, sem divergências entre resultado esperado e resultado obtido.