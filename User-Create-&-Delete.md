## Modelagem: POST /api/users/create

**Técnica:** Particionamento de Equivalência

O endpoint recebe `name`, `email` e `password`. As partições cobrem a validade de cada campo obrigatório.

| ID | Partição | Tipo | Descrição | Status Esperado |
|---|---|---|---|---|
| TC-01 | Dados válidos | Válida | Todos os campos corretos | 200 OK |
| TC-02 | Nome vazio | Inválida | Campo name com string vazia | 400 Bad Request |
| TC-03 | Email inválido | Inválida | Email sem formato válido | 400 Bad Request |
| TC-04 | Senha curta | Inválida | Password com menos de 6 caracteres | 400 Bad Request |

---

## Documentação: POST /api/users/create

**Descrição:** Cria um novo usuário no sistema.

**URL:** `POST /api/users/create`

**Cabeçalhos:**

| Cabeçalho | Valor |
|---|---|
| Content-Type | application/json |

**Corpo da Requisição:**

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| name | string | Sim | Nome do usuário. Mínimo 1, máximo 256 caracteres |
| email | string | Sim | Email válido. Máximo 254 caracteres |
| password | string | Sim | Senha. Mínimo 6, máximo 500 caracteres |

```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "12345678"
}
```

**Respostas:**

| Código | Descrição |
|---|---|
| 200 | Usuário criado com sucesso |
| 400 | Dados inválidos — erro de validação |

Exemplo de resposta (200):
```json
{
  "id": 2,
  "name": "João Silva",
  "email": "joao@email.com",
  "createdAt": "2026-06-17T02:40:11.0414369Z"
}
```

Exemplo de resposta (400):
```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."]
  }
}
```

---

## Implementação no Postman: POST /api/users/create

**Pré-requisitos:**
- API rodando em `http://localhost:5281`
- Postman instalado

**TC-01 — Dados válidos**

Body:
```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "12345678"
}
```

Script (Tests):
```javascript
pm.test("Status 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém id", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("id");
});

pm.test("Resposta contém name correto", function () {
    var json = pm.response.json();
    pm.expect(json.name).to.eql("João Silva");
});

pm.environment.set("userId", pm.response.json().id);
```

**TC-02 — Nome vazio**

Body:
```json
{
  "name": "",
  "email": "joao@email.com",
  "password": "12345678"
}
```

Script (Tests):
```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Erro de validação do nome", function () {
    var json = pm.response.json();
    pm.expect(json.errors).to.have.property("Name");
});
```

**TC-03 — Email inválido**

Body:
```json
{
  "name": "João Silva",
  "email": "emailinvalido",
  "password": "12345678"
}
```

Script (Tests):
```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Erro de validação do email", function () {
    var json = pm.response.json();
    pm.expect(json.errors).to.have.property("Email");
});
```

**TC-04 — Senha curta**

Body:
```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "123"
}
```

Script (Tests):
```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Erro de validação da senha", function () {
    var json = pm.response.json();
    pm.expect(json.errors).to.have.property("Password");
});
```

---

## Relatório: POST /api/users/create

**Data de execução:** 17/06/2026
**Ambiente:** Local — `http://localhost:5281`

| ID | Descrição | Esperado | Obtido | Status |
|---|---|---|---|---|
| TC-01 | Dados válidos | 200 | 200 | Aprovado |
| TC-02 | Nome vazio | 400 | 400 | Aprovado |
| TC-03 | Email inválido | 400 | 400 | Aprovado |
| TC-04 | Senha curta | 400 | 400 | Aprovado |

**Evidências:**

TC-01 — Dados válidos

<img width="955" height="598" alt="image" src="https://github.com/user-attachments/assets/158d18d1-c973-4632-b435-40e275c76c04" />

TC-02 — Nome vazio

<img width="960" height="573" alt="image" src="https://github.com/user-attachments/assets/d5a6763a-8e98-4120-824e-8fac59c6a57a" />

TC-03 — Email inválido

<img width="951" height="571" alt="image" src="https://github.com/user-attachments/assets/a87ecd07-982d-47db-8416-79e8af90c9e6" />

TC-04 — Senha curta

<img width="955" height="580" alt="image" src="https://github.com/user-attachments/assets/cae2f105-3c06-48e7-a33b-2bda259989b1" />

---

## Modelagem: DELETE /api/users/{id}/delete

**Técnica:** Particionamento de Equivalência

O endpoint recebe um `id` como parâmetro de rota. As partições são definidas pela existência do usuário no banco.

| ID | Partição | Tipo | Parâmetro | Status Esperado |
|---|---|---|---|---|
| TC-05 | ID existente | Válida | id de usuário cadastrado | 204 No Content |
| TC-06 | ID inexistente | Inválida | id = 99999 | 404 Not Found |

---

## Documentação: DELETE /api/users/{id}/delete

**Descrição:** Remove permanentemente um usuário pelo seu ID.

**URL:** `DELETE /api/users/{id}/delete`

**Parâmetros de Rota:**

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id | int | Sim | ID do usuário a ser removido |

**Respostas:**

| Código | Descrição |
|---|---|
| 204 | Usuário removido com sucesso |
| 404 | Usuário não encontrado |

---

## Implementação no Postman: DELETE /api/users/{id}/delete

**Pré-requisitos:**
- API rodando em `http://localhost:5281`
- Usuário existente no banco com ID conhecido

**TC-05 — ID existente**

URL: `http://localhost:5281/api/users/{id}/delete` (substituir {id} por um ID válido)

Script (Tests):
```javascript
pm.test("Status 204", function () {
    pm.response.to.have.status(204);
});
```

**TC-06 — ID inexistente**

URL: `http://localhost:5281/api/users/99999/delete`

Script (Tests):
```javascript
pm.test("Status 404", function () {
    pm.response.to.have.status(404);
});
```

---

## Relatório: DELETE /api/users/{id}/delete

**Data de execução:** 17/06/2026
**Ambiente:** Local — `http://localhost:5281`

| ID | Descrição | Esperado | Obtido | Status |
|---|---|---|---|---|
| TC-05 | ID existente | 204 | 204 | Aprovado |
| TC-06 | ID inexistente | 404 | 404 | Aprovado |

**Evidências:**

TC-05 — ID existente

<img width="955" height="549" alt="image" src="https://github.com/user-attachments/assets/5a7f2e20-5a2d-4998-a515-49334e073de7" />

TC-06 — ID inexistente

<img width="960" height="558" alt="image" src="https://github.com/user-attachments/assets/1655bc04-b42c-4317-8a92-61502907ed19" />