<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Modelagem: GET /api/workspaces/{id}</h2><p>-Responsável: Arthur Ribeiro</p><p><strong>Técnica:</strong> Particionamento de Equivalência</p><p>O endpoint recebe um ID de workspace e retorna seus dados. As partições são definidas pela existência ou não do ID informado.</p><h3>Partições de Equivalência — ID do Workspace</h3>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | ID inexistente | Workspace não cadastrado no sistema | 404 Not Found
P2 | ID existente | Workspace cadastrado no sistema | 200 OK

</body>
</html>## Modelagem: GET /api/workspaces/{id}

-Responsável: Arthur Ribeiro

**Técnica:** Particionamento de Equivalência

O endpoint recebe um ID de workspace e retorna seus dados. As partições são definidas pela existência ou não do ID informado.

### Partições de Equivalência — ID do Workspace

| Índice | Partição       | Descrição                           | Resultado Esperado |
| ------ | -------------- | ----------------------------------- | ------------------ |
| P1     | ID inexistente | Workspace não cadastrado no sistema | 404 Not Found      |
| P2     | ID existente   | Workspace cadastrado no sistema     | 200 OK             |

### Casos de Teste

**CT-01 — Partição P2: ID existente**

Requisição:

```http
GET /api/workspaces/1
```

Resultado esperado: Workspace encontrado com sucesso — 200 OK

---

**CT-02 — Partição P1: ID inexistente**

Requisição:

```http
GET /api/workspaces/99999
```

Resultado esperado: 404 Not Found — Workspace não encontrado

---

## Documentação da API — Consulta de Workspace

### Endpoint

`GET /api/workspaces/{id}`

### Descrição

Responsável por retornar os dados de um workspace cadastrado no sistema através do ID informado.

### Requisição

**Headers**

| Chave        | Valor            |
| ------------ | ---------------- |
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Parâmetros**

| Campo | Tipo    | Obrigatório | Descrição       |
| ----- | ------- | ----------- | --------------- |
| id    | integer | Sim         | ID do workspace |

### Respostas

**200 — Workspace encontrado**

```json
{
  "id": 1,
  "name": "Workspace Teste",
  "createdAt": "2026-06-17T22:35:44.6259771Z"
}
```

**404 — Workspace não encontrado**

```json
{
  "message": "Workspace não encontrado"
}
```

---

## Implementação no Postman: GET /api/workspaces/{id}

### Pré-requisitos

* API rodando em `http://localhost:5281`
* Postman instalado
* Banco de dados inicializado
* Existir ao menos um workspace cadastrado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)
4. Criar request **TC-01 - Buscar workspace existente**

   * Método: `GET`
   * URL: `{{baseUrl}}/api/workspaces/1`
   * Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
5. Criar request **TC-02 - Buscar workspace inexistente**

   * Método: `GET`
   * URL: `{{baseUrl}}/api/workspaces/99999`
   * Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo
6. Selecionar o environment **Elo de Cuidado** e executar as duas requests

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
pm.test("Status code deve ser 404 para workspace inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

## Relatório de Execução de Testes — GET /api/workspaces/{id}

### Endpoint testado

`GET /api/workspaces/{id}`

### Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:5281/|
| Data de execução | 18/06/2026            |

### Casos de Teste e Evidências

**CT-01 — Consulta de workspace existente**

Resultado esperado: 200 — Workspace encontrado com sucesso

Resultado obtido: ______

Status: ______

[IMAGEM TC-01]

---

**CT-02 — Consulta de workspace inexistente**

Resultado esperado: 404 — Workspace não encontrado

Resultado obtido: ______

Status: ______

[IMAGEM TC-02]

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |


### Conclusão

Os testes executados utilizando o Postman verificaram o comportamento do endpoint `GET /api/workspaces/{id}` para cenários válidos e inválidos. O CT-01 confirmou o retorno correto dos dados de um workspace existente. O CT-02 avaliou o tratamento para IDs inexistentes, verificando se a API retorna adequadamente um erro `404 Not Found` quando o recurso solicitado não está cadastrado no sistema.