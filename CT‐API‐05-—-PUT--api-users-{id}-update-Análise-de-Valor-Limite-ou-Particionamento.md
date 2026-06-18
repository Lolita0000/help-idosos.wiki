# Modelagem de Teste de API — Atualização de Usuário

**Responsável:** Pedro Antônio Aires Coelho  
**Técnica:** Particionamento de Equivalência  
**Endpoint:** `PUT /api/users/{id}/update`  

A técnica de Particionamento de Equivalência será aplicada ao parâmetro de rota `{id}` (Identificador do usuário) e ao comportamento do sistema perante a existência do registro.

### Partições de Equivalência — ID do Usuário
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | ID de usuário existente | Um número inteiro válido correspondente a um usuário no banco de dados. | 200 OK — Usuário atualizado com sucesso |
| P2 | ID de usuário inexistente | Um número inteiro válido, mas que não existe no banco de dados. | 404 Not Found — Usuário não encontrado |
| P3 | ID em formato inválido | Um valor não numérico (ex: letras ou caracteres especiais). | 400 Bad Request — Erro de validação de rota |

---

## Casos de Teste

### CT01 — Partição P1: ID de usuário existente
**URL:** `PUT /api/users/1/update` *(Assumindo que o ID 1 exista)* **Body da Requisição:**
```json
{
  "Name": "Nome Atualizado",
  "Email": "email.atualizado@email.com"
}
```
**Resultado esperado:** Status `200 OK`

### CT02 — Partição P2: ID de usuário inexistente
**URL:** `PUT /api/users/9999/update`  
**Body da Requisição:**
```json
{
  "Name": "Usuario Fantasma"
}
```
**Resultado esperado:** Status `404 Not Found`

### CT03 — Partição P3: ID em formato inválido
**URL:** `PUT /api/users/abc/update`  
**Body da Requisição:**
```json
{
  "Name": "Teste de Falha"
}
```
**Resultado esperado:** Status `400 Bad Request`

---

## Documentação da API — Atualização de Usuário

**Endpoint:** `PUT /api/users/{id}/update`  
**Descrição:** Atualiza os dados de um usuário existente. Todos os campos no body são opcionais.

**Requisição**
* **Headers:** `Content-Type: application/json`
* **Parâmetro de Rota:** `id` (integer, obrigatório)
* **Body:**
```json
{
  "Name": "string (opcional)",
  "Email": "string (opcional)",
  "Password": "string (opcional)"
}
```

**Respostas**
* **200 OK:** Quando o usuário é atualizado com sucesso. Retorna os dados atualizados.
* **404 Not Found:** Quando o ID não corresponde a nenhum usuário cadastrado.
* **400 Bad Request:** Quando o tipo de dado do ID é inválido ou há erro de sintaxe.

---

## Implementação no Postman

**Configuração padrão da requisição**
* **Método:** PUT
* **Headers:** Key: `Content-Type`, Value: `application/json`

### Caso de Teste 01 — Sucesso (200 OK)
**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

### Caso de Teste 02 — Usuário Inexistente (404 Not Found)
**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```

### Caso de Teste 03 — Formato Inválido (400 Bad Request)
**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Relatório de Execução de Testes

**Endpoint testado:** `PUT /api/users/{id}/update`  
**Ambiente de testes:** Ferramenta Postman / Ambiente Local  
**Data de execução:** 18/06/2026  

### Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

### Casos de Teste e Evidências

**CT01 — ID existente**
* **Resultado esperado:** 200 OK
* **Resultado obtido:** 200 OK
* **Status:** Aprovado

**Evidência CT01:**
> Print do Postman mostrando o Body enviado e a resposta 200 OK.

<img width="1092" height="397" alt="image" src="https://github.com/user-attachments/assets/f4a6afce-8918-41a9-8618-528f1eb18447" />


**CT02 — ID inexistente**
* **Resultado esperado:** 404 Not Found
* **Resultado obtido:** 404 Not Found
* **Status:** Aprovado

**Evidência CT02:**
> Print do Postman mostrando a requisição para o ID 9999 e a resposta 404 Not Found.

<img width="1080" height="403" alt="image" src="https://github.com/user-attachments/assets/2c3aa6f8-8187-4ef1-a26a-7d9f754dc81a" />

**CT03 — ID inválido**
* **Resultado esperado:** 400 Bad Request
* **Resultado obtido:** 400 Bad Request
* **Status:** Aprovado

**Evidência CT03:**
> Print do Postman mostrando a requisição com letras na URL ("abc") e a resposta 400 Bad Request.

<img width="1112" height="437" alt="image" src="https://github.com/user-attachments/assets/4f31feb8-5e2f-4744-9366-f8ab3aef40ec" />