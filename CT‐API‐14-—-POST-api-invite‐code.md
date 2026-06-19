<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Modelagem: POST /api/invite-code</h2><p>-Responsável: Arthur Ribeiro</p><p><strong>Técnica:</strong> Particionamento de Equivalência</p><p>O endpoint gera códigos de convite para utilização no sistema. As partições são definidas pela validade dos dados enviados na requisição.</p><h3>Partições de Equivalência — Corpo da Requisição</h3>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Requisição válida | Dados corretos para geração do código | 200 OK
P2 | Requisição inválida | Campos obrigatórios ausentes | 400 Bad Request

</body>
</html>## Modelagem: POST /api/invite-code

-Responsável: Arthur Ribeiro

**Técnica:** Particionamento de Equivalência

O endpoint gera códigos de convite para utilização no sistema. As partições são definidas pela validade dos dados enviados na requisição.

### Partições de Equivalência — Corpo da Requisição

| Índice | Partição            | Descrição                             | Resultado Esperado |
| ------ | ------------------- | ------------------------------------- | ------------------ |
| P1     | Requisição válida   | Dados corretos para geração do código | 200 OK             |
| P2     | Requisição inválida | Campos obrigatórios ausentes          | 400 Bad Request    |

### Casos de Teste

**CT-01 — Partição P1: Requisição válida**

```json
{
  "workspaceId": 1
}
```

Resultado esperado: Código de convite gerado com sucesso — 200 OK

---

**CT-02 — Partição P2: Requisição inválida**

```json
{}
```

Resultado esperado: 400 Bad Request — Dados obrigatórios não informados

---

## Documentação da API — Geração de Código de Convite

### Endpoint

`POST /api/invite-code`

### Descrição

Responsável pela geração de códigos de convite para inclusão de usuários em um workspace. Recebe os dados necessários para criar um novo código e retorna as informações geradas.

### Requisição

**Headers**

| Chave        | Valor            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

### Body

| Campo       | Tipo    | Obrigatório | Descrição                  |
| ----------- | ------- | ----------- | -------------------------- |
| workspaceId | integer | Sim         | Identificador do workspace |

```json
{
  "workspaceId": 1
}
```

### Respostas

**200 — Código gerado com sucesso**

```json
{
  "id": 1,
  "code": "ABC123",
  "createdAt": "2026-06-17T22:35:44.6259771Z"
}
```

**400 — Erro de validação**

```json
{
  "message": "Dados inválidos"
}
```

---

## Implementação no Postman: POST /api/invite-code

### Pré-requisitos

* API rodando em `http://localhost:5281`
* Postman instalado
* Banco de dados inicializado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)

2. Adicionar variável `baseUrl` com valor `http://localhost:5281`

3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)

4. Criar request **TC-01 - Gerar código válido:**

   * Método: `POST`
   * URL: `{{baseUrl}}/api/invite-code`
   * Aba **Body**: selecionar `raw` > `JSON`
   * Conteúdo do body:

```json
{
  "workspaceId": 1
}
```

* Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo

5. Criar request **TC-02 - Requisição inválida:**

   * Método: `POST`
   * URL: `{{baseUrl}}/api/invite-code`
   * Aba **Body**: selecionar `raw` > `JSON`
   * Conteúdo do body:

```json
{}
```

* Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo

6. Selecionar o environment **Elo de Cuidado** e executar as duas requests

### Script - TC-01

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém ID", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("id");
});

pm.test("Resposta contém código de convite", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("code");
});

pm.test("Resposta contém data de criação", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("createdAt");
});
```

### Script - TC-02

```javascript
pm.test("Status code deve ser 400 para requisição inválida", function () {
    pm.response.to.have.status(400);
});
```

---

## Relatório de Execução de Testes — POST /api/invite-code

### Endpoint testado

`POST /api/invite-code`

### Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:5281/ |
| Data de execução | 19/06/2026            |

### Casos de Teste e Evidências

**CT-01 — Geração de código com dados válidos**

Resultado esperado: 200 — Código gerado com sucesso

Resultado obtido: 200

Status: 200


---

**CT-02 — Geração de código com dados inválidos**

Resultado esperado: 400 — Dados inválidos

Resultado obtido: 400

Status: 400


---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 1       | 1        |


### Conclusão

Os testes executados utilizando o Postman verificaram o comportamento do endpoint `POST /api/invite-code` para cenários válidos e inválidos. O CT-01 avaliou a geração correta de códigos de convite quando os dados obrigatórios são informados. Já o CT-02 verificou o tratamento da API para requisições incompletas, validando se o sistema rejeita corretamente solicitações sem os campos obrigatórios.