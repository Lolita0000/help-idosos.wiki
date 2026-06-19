## Modelagem: POST /api/workspaces

-Responsável: Gabriel Eduardo Barbosa da Silva

**Técnica:** Particionamento de Equivalência

O endpoint recebe `name`. As partições são definidas pela presença ou ausência do nome do workspace.

### Partições de Equivalência — Email

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Payload inválido | Propriedade `name` ausente, nula ou vazia | 400 Bad Request |
| P2 | Payload válido | Propriedade `name` escrita corretamente | 200 OK |

### Casos de Teste

**CT-01 — Partição P2: Payload válido**

```json
{ "name": "Workspace do Gabriel" }
```

Resultado esperado: Workspace criado com sucesso — 200 OK

---

**CT-02 — Partição P1: Payload inválido**

```json
{ "name": "" }
```
ou body vazio:


```json
{}
```
Resultado esperado: 400 Bad Request — Erro de validação dos dados

---

## Documentação da API — Criação de Workspace

### Endpoint
`POST /api/workspaces`

### Descrição
Responsável por criar um novo workspace no sistema. Retorna os dados do workspace recém-criado, incluindo seu ID gerado pelo banco.

### Requisição

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Body**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| name | string | Sim | Nome do Workspace |

```json
{
  "name": "string"
}
```

### Respostas

**200 — Workspace criado com sucesso**

```json
{
  "id": 1,
  "name": "Workspace do Gabriel",
  "createdAt": "2026-06-18T10:15:30.123456",
  "updatedAt": null
}
```

**400 — Campos obrigatórios ausentes**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "name": [
      "The name field is required."
    ]
  },
  "traceId": "00-792a7bf3f922f59827c95571968c51a1-041a6fd868f27ae0-00"
}
```

---

## Implementação no Postman: POST /api/workspaces

### Pré-requisitos

- API rodando em `http://localhost:5281`
- Postman instalado
- Banco de dados inicializado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)
4. Criar request **TC-01 - Criar workspace com dados válidos:**
   - Método: `POST`
   - URL: `{{baseUrl}}/api/workspaces`
   - Aba **Body**: selecionar `raw` > `JSON`
   - Conteúdo do body:
```json
{
  "name": "Workspace do Gabriel"
}
```
   - Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
5. Criar request **TC-02 - Criar workspace com dados inválidos:**
   - Método: `POST`
   - URL: `{{baseUrl}}/api/workspaces`
   - Aba **Body**: selecionar `raw` > `JSON`
   - Conteúdo do body:
```json
{
  "name": ""
}
```
   - Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo
6. Selecionar o environment **Elo de Cuidado** e executar as duas requests

### Script - TC-01

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém ID gerado maior que zero", function () {
    let body = pm.response.json();
    pm.expect(body.id).to.be.above(0);
});

pm.test("Nome retornado deve ser igual ao enviado", function () {
    let body = pm.response.json();
    let requestBody = JSON.parse(pm.request.body.raw);
    pm.expect(body.name).to.eql(requestBody.name);
});
```

### Script - TC-02

```javascript
pm.test("Status code deve ser 400 para payload inválido", function () {
    pm.response.to.have.status(400);
});

pm.test("A resposta de erro deve detalhar a falha de validação", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("errors");
});
```

---

## Relatório de Execução de Testes — POST /api/workspaces

### Endpoint testado
`POST /api/workspaces`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5281 |
| Data de execução | 17/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Criação com payload válido**

Resultado esperado: 200 - Workspace retornado com sucesso e ID gerado.

Resultado obtido: 200 — Workspace retornado com sucesso e ID gerado.

Status: Aprovado

[IMAGEM TC-01]

---

**CT-02 — Criação com payload inválido**

Resultado esperado: 400 — Bad Request informando o erro de validação.

Resultado obtido: 400 — Bad Request informando o erro de validação.

Status: Aprovado

[IMAGEM TC-02]

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

## Evidências:

- Teste Válido:

<img width="1600" height="1005" alt="image" src="https://github.com/user-attachments/assets/25547b07-f533-404a-a651-ea147d18cedd" />

- Teste inválido:

<img width="1374" height="868" alt="image" src="https://github.com/user-attachments/assets/2b768b9d-338d-42e4-b8cd-475f2b4317fa" />


### Conclusão

Os testes executados confirmaram o comportamento esperado do endpoint POST /api/workspaces. O CT-01 atendeu aos requisitos persistindo o dado e retornando as informações no status 200 OK. O CT-02 provou a resiliência básica da API, que impediu o cadastro de uma entidade sem nome e retornou apropriadamente o erro 400 Bad Request, de acordo com o padrão do framework.