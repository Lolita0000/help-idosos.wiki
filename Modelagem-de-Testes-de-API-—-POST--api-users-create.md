## Modelagem: POST /api/users/create
**Técnica:** Particionamento de Equivalência

O endpoint recebe `name`, `email` e `password` (todos obrigatórios). As partições são definidas pela validade do formato do email informado no cadastro.

### Partições de Equivalência — Email

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Email inválido | Email sem o caractere @ | 400 Bad Request |
| P2 | Email válido | Email com formato correto | 200 OK |

### Casos de Teste

**CT-01 — Partição P2: Email válido**

```json
{
  "name": "Maria Teste",
  "email": "maria@email.com",
  "password": "Senha@123"
}
```

**Resultado esperado:** Usuário criado com sucesso — 200 OK

---

**CT-02 — Partição P1: Email inválido**

```json
{
  "name": "Maria Teste",
  "email": "emailinvalido",
  "password": "Senha@123"
}
```

**Resultado esperado:** 400 Bad Request — Email inválido

---

## Documentação da API — Criação de Usuário

### Endpoint
`POST /api/users/create`

### Descrição
Responsável pelo cadastro de novos usuários no sistema.

### Requisição

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Body**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| name | string | Sim | Nome completo do usuário |
| email | string | Sim | Endereço de email do usuário |
| password | string | Sim | Senha de acesso do usuário |

```json
{
  "name": "string",
  "email": "string",
  "password": "string"
}
```

### Respostas

**200 — Usuário criado com sucesso**

```json
{
  "id": 1,
  "name": "Maria Teste",
  "email": "maria@email.com",
  "createdAt": "2026-06-17T22:35:44.6259771Z"
}
```

**400 — Campos obrigatórios ausentes**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Email": ["The Email field is required."],
    "Password": ["The Password field is required."]
  }
}
```

---

## Implementação no Postman: POST /api/users/create

### Configuração padrão da requisição

**URL:** `POST http://localhost:5281/api/users/create`

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

### Caso de Teste 01 — Usuário válido

**Body (Request)**
```json
{
  "name": "Maria Teste",
  "email": "maria@email.com",
  "password": "Senha@123"
}
```

**Testes (Postman — Scripts — Post-res)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém ID do usuário", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("id");
});

pm.test("Resposta contém email cadastrado", function () {
    let body = pm.response.json();
    pm.expect(body.email).to.eql("maria@email.com");
});
```

### Caso de Teste 02 — Email inválido

**Body (Request)**
```json
{
  "name": "Maria Teste",
  "email": "emailinvalido",
  "password": "Senha@123"
}
```

**Testes (Postman — Scripts — Post-res)**
```javascript
pm.test("Status code deve ser 400 para email inválido", function () {
    pm.response.to.have.status(400);
});
```

---

## Relatório de Execução de Testes — POST /api/users/create

### Endpoint testado
`POST /api/users/create`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5281 |
| Data de execução | 17/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Cadastro com dados válidos**

Resultado esperado: 200 — Usuário criado com sucesso

Resultado obtido: 200 — Usuário criado com sucesso

Status: ✅ Aprovado

[COLOQUE AQUI O PRINT DO TC-01 — PASSED]

---

**CT-02 — Email em formato inválido**

Resultado esperado: 400 — Email inválido

Resultado obtido: 200 — Usuário criado com sucesso

Status: ❌ Reprovado

[COLOQUE AQUI O PRINT DO TC-02 — FAILED]

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 1 | 1 |

<img width="1600" height="1005" alt="image" src="https://github.com/user-attachments/assets/4c266f72-fa01-478b-a48b-4860919c2230" />


### Conclusão

O CT-02 revelou um bug no sistema: o endpoint `POST /api/users/create` não valida o formato do email informado, aceitando valores sem o caractere `@` e retornando 200 OK quando o esperado seria 400 Bad Request. Recomenda-se a implementação de validação de formato de email no backend.