<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem: POST /api/invite-code</h1><p>-Responsável: Maria Sabrina Pinho dos Santos</p><p><strong>Técnica:</strong> Particionamento de Equivalência</p><p>O endpoint <code inline="">POST /api/invite-code</code> é responsável pela criação de códigos de convite no sistema. Os testes foram definidos considerando a validação dos dados enviados na requisição e o comportamento esperado para entradas válidas e inválidas.</p><h3>Partições de Equivalência — Código de Convite</h3>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Dados válidos | Requisição contendo todos os campos obrigatórios preenchidos corretamente | 200 OK / 201 Created
P2 | Dados inválidos | Requisição com campos obrigatórios ausentes ou informações inválidas | 400 Bad Request

<hr><h1>Evidências</h1><h2>Teste válido:</h2><p>
<img width="496" height="151" alt="image" src="https://github.com/user-attachments/assets/368afb24-714b-440f-8b0c-c185a9dff0a5" />


</p><hr><h2>Teste inválido:</h2><p>
<img width="523" height="130" alt="image" src="https://github.com/user-attachments/assets/e37c400f-1285-4d42-943b-36d19452e0de" />


</p><hr><h1>Conclusão</h1><p>Os testes realizados utilizando o Postman no endpoint <code inline="">POST /api/invite-code</code> tiveram como objetivo validar o comportamento da API na criação de códigos de convite.</p><p>O teste com dados válidos verifica se o sistema permite a criação correta do convite e retorna as informações esperadas. Já o teste com dados inválidos avalia se a API realiza corretamente as validações dos campos obrigatórios, impedindo requisições inconsistentes.</p><p>Após a execução dos testes, os resultados devem ser analisados para identificar possíveis falhas de validação ou comportamento inesperado do endpoint.</p></body></html><!--EndFragment-->
</body>
</html># Modelagem: POST /api/invite-code

-Responsável: Maria Sabrina Pinho dos Santos

**Técnica:** Particionamento de Equivalência

O endpoint `POST /api/invite-code` é responsável pela criação de códigos de convite no sistema. Os testes foram definidos considerando a validação dos dados enviados na requisição e o comportamento esperado para entradas válidas e inválidas.

### Partições de Equivalência — Código de Convite

| Índice | Partição        | Descrição                                                                 | Resultado Esperado   |
| ------ | --------------- | ------------------------------------------------------------------------- | -------------------- |
| P1     | Dados válidos   | Requisição contendo todos os campos obrigatórios preenchidos corretamente | 200 OK / 201 Created |
| P2     | Dados inválidos | Requisição com campos obrigatórios ausentes ou informações inválidas      | 400 Bad Request      |

---

## Casos de Teste

### **CT-01 — Partição P1: Criação de código de convite válido**

```json
{
  "email": "usuario@email.com"
}
```

Resultado esperado: Código de convite criado com sucesso — 200 OK / 201 Created

---

### **CT-02 — Partição P2: Criação de código de convite com dados inválidos**

```json
{
  "email": ""
}
```

Resultado esperado: 400 Bad Request — Dados obrigatórios inválidos

---

# Documentação da API — Criação de Código de Convite

## Endpoint

`POST /api/invite-code`

## Descrição

Responsável pela geração de um código de convite utilizado pelo sistema para permitir a entrada ou associação de novos usuários.

## Requisição

### Headers

| Chave        | Valor            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

### Body

| Campo | Tipo   | Obrigatório | Descrição                             |
| ----- | ------ | ----------- | ------------------------------------- |
| email | string | Sim         | Email do usuário associado ao convite |

```json
{
  "email": "string"
}
```

---

# Respostas

## **200/201 — Código de convite criado com sucesso**

```json
{
  "id": 1,
  "code": "ABC123",
  "email": "usuario@email.com",
  "createdAt": "2026-06-18T14:00:00Z"
}
```

---

## **400 — Dados inválidos**

```json
{
  "status": 400,
  "message": "Dados inválidos."
}
```

---

# Implementação no Postman: POST /api/invite-code

## Pré-requisitos

* API rodando localmente
* Postman instalado
* Banco de dados inicializado

---

## Passo a passo

1. Abrir o Postman e criar uma Collection chamada:

**Elo de Cuidado - Testes**

2. Criar a requisição:

**CT-01 - Criar código de convite válido**

* Método: `POST`
* URL:

```
{{baseUrl}}/api/invite-code
```

* Aba **Body**
* Selecionar `raw` → `JSON`

Body:

```json
{
  "email": "usuario@email.com"
}
```

---

3. Criar a requisição:

**CT-02 - Dados inválidos**

* Método: `POST`
* URL:

```
{{baseUrl}}/api/invite-code
```

Body:

```json
{
  "email": ""
}
```

---

# Scripts Postman

## Script — CT-01

```javascript
pm.test("Status code deve ser 200 ou 201", function () {
    pm.expect(pm.response.code).to.be.oneOf([200,201]);
});

pm.test("Resposta contém código de convite", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("code");
});

pm.test("Resposta contém email informado", function () {
    let body = pm.response.json();
    pm.expect(body.email).to.eql("usuario@email.com");
});
```

---

## Script — CT-02

```javascript
pm.test("Status code deve ser 400 para dados inválidos", function () {
    pm.response.to.have.status(400);
});
```

---

# Relatório de Execução de Testes — POST /api/invite-code

## Endpoint testado

`POST /api/invite-code`

---

## Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:5281/ |
| Data de execução | 18/06/2026            |

---

# Casos de Teste e Evidências

## **CT-01 — Criação de código de convite válido**

Resultado esperado:

200 OK / 201 Created — Código criado com sucesso

Resultado obtido:

[Preencher após execução]

Status:

Aprovado / Reprovado

Evidência:

[IMAGEM CT-01]

---

## **CT-02 — Criação de código de convite com dados inválidos**

Resultado esperado:

400 Bad Request — Dados inválidos

Resultado obtido:

[Preencher após execução]

Status:

Aprovado / Reprovado

Evidência:

[IMAGEM CT-02]

---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | -         | -          |

---

# Evidências

## Teste válido:

[Inserir imagem do Postman]

---

## Teste inválido:

[Inserir imagem do Postman]

---

# Conclusão

Os testes realizados utilizando o Postman no endpoint `POST /api/invite-code` tiveram como objetivo validar o comportamento da API na criação de códigos de convite.

O teste com dados válidos verifica se o sistema permite a criação correta do convite e retorna as informações esperadas. Já o teste com dados inválidos avalia se a API realiza corretamente as validações dos campos obrigatórios, impedindo requisições inconsistentes.

Após a execução dos testes, os resultados devem ser analisados para identificar possíveis falhas de validação ou comportamento inesperado do endpoint.