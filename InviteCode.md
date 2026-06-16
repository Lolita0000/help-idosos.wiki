# Modelagem: POST /api/invite-code

**Técnica:** Particionamento de Equivalência

O endpoint recebe `workspaceId` (obrigatório) e `expiresAt` (opcional). As partições são definidas pela validade do `workspaceId`.

| ID    | Partição                          | Tipo     | Body                        | Status Esperado |
|-------|-----------------------------------|----------|-----------------------------|-----------------|
| TC-01 | `workspaceId` existente, sem `expiresAt` | Válida   | `{"workspaceId": 1}`        | 200 OK          |
| TC-02 | `workspaceId` inexistente         | Inválida | `{"workspaceId": 99999}`    | 500             |

> TC-02 retorna 500 por violação de FK. O serviço não valida existência do workspace antes de inserir.

---

# Documentação: POST /api/invite-code

**Descrição:** Gera um novo código de convite vinculado a um workspace existente.

**URL:** `POST /api/invite-code`

**Cabeçalhos:**

| Cabeçalho    | Valor            |
|--------------|------------------|
| Content-Type | application/json |

**Corpo da Requisição:**

| Campo       | Tipo              | Obrigatório | Descrição                                              |
|-------------|-------------------|-------------|--------------------------------------------------------|
| workspaceId | int               | Sim         | ID do workspace ao qual o convite será vinculado       |
| expiresAt   | datetime ISO 8601 | Não         | Data de expiração. Padrão: 7 dias a partir da criação |

```json
{
  "workspaceId": 1,
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

**Respostas:**

| Código | Descrição                                        |
|--------|--------------------------------------------------|
| 200    | Código de convite criado com sucesso             |
| 500    | `workspaceId` não existe no banco de dados       |

**Exemplo de resposta (200):**

```json
{
  "id": 1,
  "workspaceId": 1,
  "code": "AB12CD34",
  "expiresAt": "2026-06-23T00:00:00Z",
  "createdAt": "2026-06-16T10:00:00Z"
}
```

---

# Implementação no Postman: POST /api/invite-code

**Pré-requisitos:**
- API rodando em `http://localhost:5281`
- Workspace com ID `1` presente no banco (seed)
- Postman instalado

**Passo a passo:**

1. Abrir Postman e criar um novo Environment chamado Elo de Cuidado (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada Elo de Cuidado - Testes (opcional)
4. Criar request **TC-01 - Criar convite válido**:
   - Método: `POST`
   - URL: `{{baseUrl}}/api/invite-code`
   - Aba Body: selecionar `raw` > `JSON`
   - Conteúdo: `{"workspaceId": 1}`
5. Na aba **Tests** do TC-01, inserir o script abaixo
6. Criar request **TC-02 – WorkspaceId inexistente** com os mesmos campos, trocando o body por `{"workspaceId": 99999}`
7. Selecionar o environment Elo de Cuidado e executar as duas requests

**Script - TC-01:**

```javascript
pm.test("Status 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém code de 8 caracteres", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("code");
    pm.expect(body.code).to.have.lengthOf(8);
});

pm.test("expiresAt está no futuro", function () {
    let body = pm.response.json();
    let expires = new Date(body.expiresAt);
    pm.expect(expires.getTime()).to.be.greaterThan(Date.now());
});

pm.environment.set("inviteCodeId", pm.response.json().id);
```

**Script - TC-02:**

```javascript
pm.test("Status 500 para workspaceId inexistente", function () {
    pm.response.to.have.status(500);
});
```

---

# Relatório: POST /api/invite-code

**Data de execução:** 16/06/2026
**Ambiente:** Local – `http://localhost:5281`

| ID    | Descrição                              | Esperado | Obtido      | Status  |
|-------|----------------------------------------|----------|-------------|---------|
| TC-01 | `workspaceId` válido, sem `expiresAt`  | 200      | [200] | [OK] |
| TC-02 | `workspaceId` inexistente              | 500      | [500] | [OK] |

**Evidências:**

<img width="756" height="749" alt="image" src="https://github.com/user-attachments/assets/27827284-76ec-459c-8ff3-e2ca8e4ee503" />

<img width="793" height="653" alt="image" src="https://github.com/user-attachments/assets/707ffe75-1aec-40ff-bd7f-56065f668863" />

---

# Modelagem: DELETE /api/invite-code/{id}

**Técnica:** Particionamento de Equivalência

O endpoint recebe um `id` como parâmetro de rota. As partições são definidas pela existência do código no banco.

| ID    | Partição        | Tipo     | Parâmetro              | Status Esperado |
|-------|-----------------|----------|------------------------|-----------------|
| TC-03 | ID existente    | Válida   | `id` gerado no TC-01   | 200 OK          |
| TC-04 | ID inexistente  | Inválida | `id = 99999`           | 404 Not Found   |

---

# Documentação: DELETE /api/invite-code/{id}

**Descrição:** Exclui permanentemente um código de convite pelo seu ID.

**URL:** `DELETE /api/invite-code/{id}`

**Parâmetros de Rota:**

| Parâmetro | Tipo | Obrigatório | Descrição                              |
|-----------|------|-------------|----------------------------------------|
| id        | int  | Sim         | ID do código de convite a ser excluído |

**Respostas:**

| Código | Descrição                              |
|--------|----------------------------------------|
| 200    | Código de convite excluído com sucesso |
| 404    | Código de convite não encontrado       |

---

# Implementação no Postman: DELETE /api/invite-code/{id}

**Pré-requisitos:**
- TC-01 executado com sucesso (variável `inviteCodeId` definida no environment)
- API rodando em `http://localhost:5281`

**Passo a passo:**

1. Na collection **Elo de Cuidado - Testes**, criar request **TC-03 - Excluir convite existente**:
   - Método: `DELETE`
   - URL: `{{baseUrl}}/api/invite-code/{{inviteCodeId}}`
   - Body: nenhum
2. Criar request **TC-04 - Excluir convite inexistente**:
   - Método: `DELETE`
   - URL: `{{baseUrl}}/api/invite-code/99999`
   - Body: nenhum
3. Executar TC-01 primeiro para popular `inviteCodeId` no environment
4. Executar TC-03 e depois TC-04

**Script - TC-03:**

```javascript
pm.test("Status 200", function () {
    pm.response.to.have.status(200);
});
```

**Script – TC-04:**

```javascript
pm.test("Status 404 para ID inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

# Relatório: DELETE /api/invite-code/{id}

**Data de execução:** 16/06/2026  
**Ambiente:** Local - `http://localhost:5281`

| ID    | Descrição            | Esperado | Obtido      | Status  |
|-------|----------------------|----------|-------------|---------|
| TC-03 | ID existente         | 200      | [200] | [OK] |
| TC-04 | ID inexistente       | 404      | [404] | [OK] |

**Evidências:**

<img width="792" height="681" alt="image" src="https://github.com/user-attachments/assets/5ce81702-604a-43a5-9cdb-609a73b11fd9" />

<img width="788" height="675" alt="image" src="https://github.com/user-attachments/assets/b080e3e6-662d-42bc-8a25-06daf9fa8b0a" />