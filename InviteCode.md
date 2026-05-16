**Técnica aplicada:** Particionamento de Equivalência  
**Endpoints cobertos:** `POST /api/invite-code` e `DELETE /api/invite-code/{id}`

---

## POST /api/invite-code

### Classes de Equivalência

| Classe | Condição | Tipo | Resultado Esperado |
|--------|----------|------|--------------------|
| CE01 | `expiresAt` é uma data futura válida | Válida | `201 Created` com o código gerado |
| CE02 | `expiresAt` é `null` | Válida | `201 Created` com expiração padrão de 7 dias |
| CE03 | `expiresAt` é uma data no passado | Inválida | `400 Bad Request` |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|----|---------|-------------------|
| CT01 | `{ "expiresAt": "2026-12-01T00:00:00Z" }` | `201` - corpo contém `id`, `code` com 8 caracteres, `expiresAt` igual ao enviado |
| CT02 | `{}` | `201` - `expiresAt` entre `now+6d` e `now+7d` |
| CT03 | `{ "expiresAt": "2020-01-01T00:00:00Z" }` | `400` |

---

## DELETE /api/invite-code/{id}

### Classes de Equivalência

| Classe | Condição | Tipo | Resultado Esperado |
|--------|----------|------|--------------------|
| CE04 | `id` corresponde a um invite existente | Válida | `200 OK` |
| CE05 | `id` não existe no banco | Inválida | `404 Not Found` |
| CE06 | `id` não é um inteiro (ex: `"abc"`) | Inválida | `400 Bad Request` |

### Casos de Teste

| ID | Entrada | Resultado Esperado |
|----|---------|-------------------|
| CT04 | `DELETE /api/invite-code/1` (id existente) | `200 OK` - invite não pode ser recuperado após deleção |
| CT05 | `DELETE /api/invite-code/999` (id inexistente) | `404 Not Found` |
| CT06 | `DELETE /api/invite-code/abc` | Não implementado |