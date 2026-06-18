## Modelagem: POST /api/users/create 

-Responsável: Letícia Rodrigues de Souza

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

Resultado esperado: Usuário criado com sucesso — 200 OK

---

**CT-02 — Partição P1: Email inválido**

```json
{
  "name": "Maria Teste",
  "email": "emailinvalido",
  "password": "Senha@123"
}
```

Resultado esperado: 400 Bad Request — Email inválido

---

## Documentação da API — Criação de Usuário

### Endpoint
`POST /api/users/create`

### Descrição
Responsável pelo cadastro de novos usuários no sistema. Recebe os dados do usuário e os persiste no banco de dados, retornando os dados do usuário criado.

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

### Pré-requisitos

- API rodando em `http://localhost:5281`
- Postman instalado
- Banco de dados inicializado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)
4. Criar request **TC-01 - Criar usuário válido:**
   - Método: `POST`
   - URL: `{{baseUrl}}/api/users/create`
   - Aba **Body**: selecionar `raw` > `JSON`
   - Conteúdo do body:
```json
{
  "name": "Maria Teste",
  "email": "maria@email.com",
  "password": "Senha@123"
}
```
   - Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
5. Criar request **TC-02 - Email inválido:**
   - Método: `POST`
   - URL: `{{baseUrl}}/api/users/create`
   - Aba **Body**: selecionar `raw` > `JSON`
   - Conteúdo do body:
```json
{
  "name": "Maria Teste",
  "email": "emailinvalido",
  "password": "Senha@123"
}
```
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

pm.test("Resposta contém email cadastrado", function () {
    let body = pm.response.json();
    pm.expect(body.email).to.eql("maria@email.com");
});

pm.test("Resposta contém nome cadastrado", function () {
    let body = pm.response.json();
    pm.expect(body.name).to.eql("Maria Teste");
});

pm.test("Resposta contém data de criação", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("createdAt");
});
```

### Script - TC-02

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

Status: Aprovado

[IMAGEM TC-01]

---

**CT-02 — Email em formato inválido**

Resultado esperado: 400 — Email inválido

Resultado obtido: 200 — Usuário criado com sucesso

Status: Reprovado

[IMAGEM TC-02]

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 1 | 1 |

## Evidências:

- Teste Válido:

<img width="1600" height="1005" alt="image" src="https://github.com/user-attachments/assets/25547b07-f533-404a-a651-ea147d18cedd" />

- Teste inválido:

<img width="1374" height="868" alt="image" src="https://github.com/user-attachments/assets/2b768b9d-338d-42e4-b8cd-475f2b4317fa" />


### Conclusão

Os testes executados utilizando o Postman revelaram uma falha no endpoint `POST /api/users/create`. O CT-01 confirmou o comportamento esperado para dados válidos, retornando 200 OK com os dados do usuário criado. Porém, o CT-02 revelou um bug no sistema: o endpoint não valida o formato do email informado, aceitando valores sem o caractere `@` e retornando 200 OK quando o esperado seria 400 Bad Request. Recomenda-se a implementação de validação de formato de email no backend antes de persistir os dados no banco.