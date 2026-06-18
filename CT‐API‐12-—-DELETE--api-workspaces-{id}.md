# Modelagem de Teste de API — Deletar Workspace

**Responsável:** Anna Júlia Cúrcio Marques  
**Técnica:** Particionamento de Equivalência  
**Endpoint:** `DELETE /api/workspaces/{id}`

A técnica de Particionamento de Equivalência será aplicada ao parâmetro de rota **{id}** (Identificador do workspace) para validar a exclusão de registros.

## Partições de Equivalência — ID do Workspace

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | ID de workspace existente | Um número inteiro válido correspondente a um workspace cadastrado. | 204 No Content — Workspace deletado com sucesso |
| P2 | ID de workspace inexistente | Um número inteiro válido, mas que não existe no sistema. | 404 Not Found — Workspace não encontrado |
| P3 | ID em formato inválido | Um valor não numérico, como letras ou caracteres especiais. | 404 Not Found — Workspace não encontrado |

## Casos de Teste

### CT01 — Partição P1: ID de workspace existente

URL: `DELETE /api/workspaces/1`

Body da Requisição:

```txt
(Vazio, pois é um método DELETE)
```

Resultado esperado: Status `204 No Content`

### CT02 — Partição P2: ID de workspace inexistente

URL: `DELETE /api/workspaces/99999`

Body da Requisição:

```txt
(Vazio)
```

Resultado esperado: Status `404 Not Found`

### CT03 — Partição P3: ID em formato inválido

URL: `DELETE /api/workspaces/abc`

Body da Requisição:

```txt
(Vazio)
```

Resultado esperado: Status `404 Not Found`

# Documentação da API — Deletar Workspace

**Endpoint:** `DELETE /api/workspaces/{id}`

**Descrição:** Remove permanentemente um workspace do sistema baseado no ID fornecido.

### Requisição

- **Headers:** `Content-Type: application/json`

- **Parâmetro de Rota:** `id` (integer, obrigatório)

- **Body:**

```txt
Nenhum
```

### Respostas

- **204 No Content:** Quando o workspace é removido com sucesso.

- **404 Not Found:** Quando o ID não corresponde a nenhum workspace cadastrado ou possui formato inválido.

## Implementação no Postman

### Configuração padrão da requisição

- **Método:** DELETE

- **Base URL:** `http://localhost:5281`

---

### Caso de Teste 01 — Sucesso (204 No Content)

**URL:** `http://localhost:5281/api/workspaces/1`

**Body:**

```txt
(Vazio)
```

**Testes (Postman - Tests):**

```javascript
pm.test("Status code deve ser 204", function () {
    pm.response.to.have.status(204);
});
```

---

### Caso de Teste 02 — Workspace inexistente (404 Not Found)

**URL:** `http://localhost:5281/api/workspaces/99999`

**Body:**

```txt
(Vazio)
```

**Testes (Postman - Tests):**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```

---

### Caso de Teste 03 — Formato inválido (404 Not Found)

**URL:** `http://localhost:5281/api/workspaces/abc`

**Body:**

```txt
(Vazio)
```

**Testes (Postman - Tests):**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```
# Relatório de Execução de Testes

**Endpoint testado:** `DELETE /api/workspaces/{id}`

**Ambiente de testes:** Ferramenta Postman / Ambiente Local

**Base URL:** `http://localhost:5281`

**Data de execução:** 18/06/2026

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 3 | 3 | 0 |

### CT01 — ID existente

**Resultado esperado:** 204 No Content

**Resultado obtido:** 204 No Content

**Status:** Aprovado

**Evidência CT01:** Print do Postman mostrando a requisição DELETE enviada para `/api/workspaces/1` e a resposta `204 No Content`.

<img width="1544" height="730" alt="image" src="https://github.com/user-attachments/assets/3a21dd36-dc3f-4776-b1ad-41a181ed5703" />


### CT02 — ID inexistente

**Resultado esperado:** 404 Not Found

**Resultado obtido:** 404 Not Found

**Status:** Aprovado

**Evidência CT02:** Print do Postman mostrando a requisição DELETE enviada para `/api/workspaces/99999` e a resposta `404 Not Found`.

<img width="1535" height="774" alt="image" src="https://github.com/user-attachments/assets/8d80676e-2f06-45cc-8d6c-80e9f0bfeb68" />


### CT03 — ID inválido

**Resultado esperado:** 404 Not Found

**Resultado obtido:** 404 Not Found

**Status:** Aprovado

**Evidência CT03:** Print do Postman mostrando a requisição DELETE enviada para `/api/workspaces/abc` e a resposta `404 Not Found`.

<img width="1547" height="748" alt="image" src="https://github.com/user-attachments/assets/3386da8a-5162-4a24-b224-6c2d60d0bcbc" />

