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