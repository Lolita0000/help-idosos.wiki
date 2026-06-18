# Modelagem de Teste de API — Atualizar Workspace

Responsável: Anna Júlia Cúrcio Marques  
Técnica: Particionamento de Equivalência  
**Endpoint:** `PATCH /api/workspaces/{id}`

A técnica de Particionamento de Equivalência será aplicada ao parâmetro de rota {id} (Identificador do workspace) para validar a atualização de registros.

## Partições de Equivalência — ID do Workspace

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | ID de workspace existente | Um número inteiro válido correspondente a um workspace cadastrado no sistema. | 200 OK — Workspace atualizado com sucesso |
| P2 | ID de workspace inexistente | Um número inteiro válido, mas que não existe no sistema. | 404 Not Found — Workspace não encontrado |
| P3 | ID em formato inválido | Um valor não numérico, como letras ou caracteres especiais. | 404 Not Found — Workspace não encontrado |

## Casos de Teste

### CT01 — Partição P1: ID de workspace existente

URL: `PATCH /api/workspaces/1`

Body da Requisição:

```json
{
  "name": "Workspace Atualizado"
}
```

Resultado esperado: Status `200 OK`

### CT02 — Partição P2: ID de workspace inexistente

URL: `PATCH /api/workspaces/99999`

Body da Requisição:

```json
{
  "name": "Workspace Atualizado"
}
```

Resultado esperado: Status `404 Not Found`

### CT03 — Partição P3: ID em formato inválido

URL: `PATCH /api/workspaces/abc`

Body da Requisição:

```json
{
  "name": "Workspace Teste"
}
```

Resultado esperado: Status `404 Not Found`

## Documentação da API — Atualizar Workspace

**Endpoint:** `PATCH /api/workspaces/{id}`

**Descrição:** Atualiza os dados de um workspace existente baseado no ID fornecido.

### Requisição

- **Headers:** `Content-Type: application/json`

- **Parâmetro de Rota:** `id` (integer, obrigatório)

- **Body:**

```json
{
  "name": "string"
}
```

### Respostas

- **200 OK:** Quando o workspace é atualizado com sucesso. Retorna os dados atualizados.

- **404 Not Found:** Quando o ID não corresponde a nenhum workspace cadastrado ou possui formato inválido.

## Implementação no Postman

### Configuração padrão da requisição

- **Método:** PATCH

- **Base URL:** `http://localhost:5281`

---

### Caso de Teste 01 — Sucesso (200 OK)

**URL:** `http://localhost:5281/api/workspaces/1`

**Body:**

```json
{
  "name": "Workspace Atualizado"
}
```

**Testes (Postman - Tests):**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

### Caso de Teste 02 — Workspace Inexistente (404 Not Found)

**URL:** `http://localhost:5281/api/workspaces/99999`

**Body:**

```json
{
  "name": "Workspace Atualizado"
}
```

**Testes (Postman - Tests):**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```

---

### Caso de Teste 03 — Formato Inválido (404 Not Found)

**URL:** `http://localhost:5281/api/workspaces/abc`

**Body:**

```json
{
  "name": "Workspace Teste"
}
```

**Testes (Postman - Tests):**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```
# Relatório de Execução de Testes

**Endpoint testado:** `PATCH /api/workspaces/{id}`

Ambiente de testes: Ferramenta Postman / Ambiente Local

Base URL: http://localhost:5281

Data de execução: 18/06/2026

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

## Casos de Teste e Evidências

### CT01 — ID existente

Resultado esperado: 200 OK  
Resultado obtido: 200 OK  
Status: Aprovado

Evidência CT01:

Print do Postman mostrando a requisição PATCH enviada para /api/workspaces/1 e a resposta 200 OK.

<img width="1191" height="630" alt="image" src="https://github.com/user-attachments/assets/6d810b44-3a48-4216-86a9-651961c30143" />


### CT02 — ID inexistente

Resultado esperado: 404 Not Found  
Resultado obtido: 404 Not Found  
Status: Aprovado

Evidência CT02:

Print do Postman mostrando a requisição PATCH enviada para /api/workspaces/99999 e a resposta 404 Not Found.

<img width="1531" height="750" alt="image" src="https://github.com/user-attachments/assets/090df579-85bb-4dc4-a66b-4a2facb1819a" />


### CT03 — ID inválido

Resultado esperado: 404 Not Found  
Resultado obtido: 404 Not Found  
Status: Aprovado

Evidência CT03:

Print do Postman mostrando a requisição PATCH enviada para /api/workspaces/abc e a resposta 404 Not Found.

<img width="1400" height="692" alt="image" src="https://github.com/user-attachments/assets/7399bd66-5411-4ab9-a9e4-edb7f03f2914" />


## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.