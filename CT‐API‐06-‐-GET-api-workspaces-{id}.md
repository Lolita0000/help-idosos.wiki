## Modelagem: POST /api/users/create 

-Responsável: Gabriel Eduardo Barbosa da Silva

**Técnica:** Particionamento de Equivalência

O endpoint recebe um `id` como parâmetro de rota. As partições são definidas pela existência do workspace no banco de dados.

### Partições de Equivalência — Email

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | ID não cadastrado no banco de dados | 404 Not Found |
| P2 | ID existente | ID de workspace presente no banco de dados | 200 OK |

### Casos de Teste

**CT-01 — Partição P2: ID existente**

Parâmetro de rota: `id = 1`

Resultado esperado: Workspace retornado com sucesso — 200 OK

---

**CT-02 — Partição P1: ID inexistente**

Parâmetro de rota: `id = 99999`

Resultado esperado: 404 Not Found — Workspace não encontrado

---

## Documentação da API — Criação de Workspace

### Endpoint
`GET /api/workspaces/{id}`

### Descrição
Responsável por retornar os dados de um workspace a partir do seu ID. Caso o workspace não seja encontrado, retorna 404.

### Requisição

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Parâmetros de Rota**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| id | int | Sim | Id do Workspace |

### Respostas

**200 — Workspace encontrado com sucesso**

```json
{
  "id": 1,
  "name": "Workspace Inicial de Teste",
  "createdAt": "2026-06-18T10:15:30.123456",
  "updatedAt": null
}
```

**404 — Workspace não encontrado**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "traceId": "00-792a7bf3f922f59827c95571968c51a1-041a6fd868f27ae0-00"
}
```

---

## Implementação no Postman: POST /api/users/create

### Pré-requisitos

- API rodando em `http://localhost:5281`
- Postman instalado
- Banco de dados inicializado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)
4. Criar request **TC-01 - Buscar workspace existente:**
   - Método: `GET`
   - URL: `{{baseUrl}}/api/workspaces/1`
   - Body: nenhum
   - Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
5. Criar request **TC-02 - Buscar workspace inexistente:**
   - Método: `GET`
   - URL: `{{baseUrl}}/api/workspaces/99999`
   - Body: nenhum
   - Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo

### Script - TC-01

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém ID do workspace", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("id");
});

pm.test("Resposta contém nome do workspace", function () {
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

## Relatório de Execução de Testes — GET /api/workspaces/{id}

### Endpoint testado
`GET /api/workspaces/{id}`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5281 |
| Data de execução | 17/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Busca com ID existente**

Resultado esperado: 200 — Workspace retornado com sucesso

Resultado obtido: 200 — Workspace retornado com sucesso

Status: Aprovado

---

**CT-02 — Busca com ID inexistente**

Resultado esperado: 404 — Workspace não encontrado

Resultado obtido: 404 — Workspace não encontrado

Status: Aprovado

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

## Evidências:

- Teste Válido (ID existente):

<img width="1592" height="998" alt="image" src="https://github.com/user-attachments/assets/9bb2ad70-e3cb-43d9-8875-7ce2811089dd" />


- Teste inválido (ID inexistente):

<img width="1587" height="985" alt="image" src="https://github.com/user-attachments/assets/0e0a4f92-46e8-4e3b-afc7-a1762399ae84" />



### Conclusão

Os testes executados utilizando o Postman confirmaram o comportamento esperado do endpoint `GET /api/workspaces/{id}`. O CT-01 retornou corretamente os dados do workspace com status 200 OK. O CT-02 confirmou que o endpoint retorna 404 Not Found quando o ID informado não existe no banco de dados, sem divergências entre resultado esperado e resultado obtido.