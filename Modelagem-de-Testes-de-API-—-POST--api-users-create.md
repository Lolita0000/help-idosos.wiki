## Modelagem: POST /api/users/create

**Técnica:** Particionamento de Equivalência

O endpoint recebe `name`, `email` e `password` (todos obrigatórios). As partições são definidas pela validade do formato do email.

| ID | Partição | Tipo | Body | Status Esperado |
|----|----------|------|------|-----------------|
| TC-01 | Dados válidos | Válida | `{"name": "Maria Teste", "email": "maria@email.com", "password": "Senha@123"}` | 200 OK |
| TC-02 | Email inválido (sem @) | Inválida | `{"name": "Maria Teste", "email": "emailinvalido", "password": "Senha@123"}` | 400 Bad Request |

> TC-02 retorna 200 pois o serviço não valida o formato do email antes de inserir.

---

## Documentação: POST /api/users/create

**Descrição:** Cria um novo usuário no sistema.

**URL:** `POST /api/users/create`

**Cabeçalhos:**

| Cabeçalho | Valor |
|-----------|-------|
| Content-Type | application/json |

**Corpo da Requisição:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| name | string | Sim | Nome do usuário |
| email | string | Sim | Email do usuário |
| password | string | Sim | Senha do usuário |

**Exemplo:**
```json
{
  "name": "Maria Teste",
  "email": "maria@email.com",
  "password": "Senha@123"
}
```

**Respostas:**

| Código | Descrição |
|--------|-----------|
| 200 | Usuário criado com sucesso |
| 400 | Campos obrigatórios ausentes |

**Exemplo de resposta (200):**
```json
{
  "id": 1,
  "name": "Maria Teste",
  "email": "maria@email.com",
  "createdAt": "2026-06-17T22:35:44.6259771Z"
}
```

---

## Implementação no Postman: POST /api/users/create

**Pré-requisitos:**
- API rodando em `http://localhost:5281`
- Postman instalado

**Passo a passo:**
1. Abrir o Postman e criar uma nova requisição
2. Método: `POST`
3. URL: `http://localhost:5281/api/users/create`
4. Aba **Body** → **raw** → **JSON**
5. Inserir o body do caso de teste
6. Aba **Scripts** → **Post-res** → inserir o script
7. Clicar em **Send**

**Script — TC-01:**
```javascript
pm.test("Status 200 para usuário válido", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém ID do usuário", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("id");
});
```

**Script — TC-02:**
```javascript
pm.test("Status 400 para email inválido", function () {
    pm.response.to.have.status(400);
});
```

---

## Relatório: POST /api/users/create

**Data de execução:** 17/06/2026
**Ambiente:** Local — `http://localhost:5281`

| ID | Descrição | Esperado | Obtido | Status |
|----|-----------|----------|--------|--------|
| TC-01 | Dados válidos | 200 | 200 | ✅ Aprovado |
| TC-02 | Email inválido | 400 | 200 | ❌ Reprovado |

**Evidências:**

[imagem TC-01]

[imagem TC-02]

**Conclusão:** O TC-02 revelou um bug no sistema — a API aceita emails em formato inválido sem retornar erro de validação.