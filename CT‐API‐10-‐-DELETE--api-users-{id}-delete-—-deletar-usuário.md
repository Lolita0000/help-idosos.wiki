# Modelagem de Teste de API — Deletar Usuário

**Responsável:** Pedro Antônio Aires Coelho  
**Técnica:** Particionamento de Equivalência  
**Endpoint:** `DELETE /api/users/{id}/delete`  

A técnica de Particionamento de Equivalência será aplicada ao parâmetro de rota `{id}` (Identificador do usuário) para validar a exclusão de registros.

### Partições de Equivalência — ID do Usuário
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | ID de usuário existente | Um número inteiro válido correspondente a um usuário no banco de dados. | 204 No Content — Usuário deletado com sucesso |
| P2 | ID de usuário inexistente | Um número inteiro válido, mas que não existe no banco. | 404 Not Found — Usuário não encontrado |
| P3 | ID em formato inválido | Um valor não numérico (ex: letras ou caracteres especiais). | 400 Bad Request — Erro de validação de rota |

---

## Casos de Teste

### CT01 — Partição P1: ID de usuário existente
**URL:** `DELETE /api/users/1/delete`  
**Body da Requisição:** *(Vazio, pois é um método DELETE)* **Resultado esperado:** Status `204 No Content`

### CT02 — Partição P2: ID de usuário inexistente
**URL:** `DELETE /api/users/9999/delete`  
**Body da Requisição:** *(Vazio)* **Resultado esperado:** Status `404 Not Found`

### CT03 — Partição P3: ID em formato inválido
**URL:** `DELETE /api/users/abc/delete`  
**Body da Requisição:** *(Vazio)* **Resultado esperado:** Status `400 Bad Request`

---

## Documentação da API — Deletar Usuário

**Endpoint:** `DELETE /api/users/{id}/delete`  
**Descrição:** Remove permanentemente um usuário do sistema baseado no ID fornecido.

**Requisição**
* **Headers:** `Content-Type: application/json`
* **Parâmetro de Rota:** `id` (integer, obrigatório)
* **Body:** Nenhum.

**Respostas**
* **204 No Content:** Quando o usuário é deletado com sucesso (nenhum corpo de resposta é retornado).
* **404 Not Found:** Quando o ID não corresponde a nenhum usuário cadastrado.
* **400 Bad Request:** Quando o tipo de dado do ID é inválido ou há erro de sintaxe.

---

## Implementação no Postman

**Configuração padrão da requisição**
* **Método:** DELETE

### Caso de Teste 01 — Sucesso (204 No Content)
**Testes (Postman - Tests):**

    pm.test("Status code deve ser 204", function () {
        pm.response.to.have.status(204);
    });

### Caso de Teste 02 — Usuário Inexistente (404 Not Found)
**Testes (Postman - Tests):**

    pm.test("Status code deve ser 404", function () {
        pm.response.to.have.status(404);
    });

### Caso de Teste 03 — Formato Inválido (400 Bad Request)
**Testes (Postman - Tests):**

    pm.test("Status code deve ser 400", function () {
        pm.response.to.have.status(400);
    });

---

## Relatório de Execução de Testes

**Endpoint testado:** `DELETE /api/users/{id}/delete`  
**Ambiente de testes:** Ferramenta Postman / Ambiente Local  
**Data de execução:** 18/06/2026  

### Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

### Casos de Teste e Evidências

**CT01 — ID existente**
* **Resultado esperado:** 204 No Content
* **Resultado obtido:** 204 No Content
* **Status:** Aprovado

**Evidência CT01:**
> Print do Postman mostrando a requisição DELETE enviada e a resposta 204 No Content.

<img width="1088" height="422" alt="image" src="https://github.com/user-attachments/assets/3bddeb6f-c935-475f-b51d-8d24a78bbe66" />

**CT02 — ID inexistente**
* **Resultado esperado:** 404 Not Found
* **Resultado obtido:** 404 Not Found
* **Status:** Aprovado

**Evidência CT02:**
> Print do Postman mostrando a requisição para o ID 9999 e a resposta 404 Not Found.

<img width="1087" height="390" alt="image" src="https://github.com/user-attachments/assets/ee8fbc87-04c6-4cfe-bc6b-27dd1bfb54b2" />

**CT03 — ID inválido**
* **Resultado esperado:** 400 Bad Request
* **Resultado obtido:** 400 Bad Request
* **Status:** Aprovado

**Evidência CT03:**
> Print do Postman mostrando a requisição com letras na URL ("abc") e a resposta 400 Bad Request.

<img width="1095" height="402" alt="image" src="https://github.com/user-attachments/assets/b283dbda-d720-48ae-9603-a295554de3ee" />