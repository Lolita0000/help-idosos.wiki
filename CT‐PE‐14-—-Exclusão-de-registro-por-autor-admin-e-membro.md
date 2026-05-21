**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-14 |
| Título | Exclusão de registro por autor, admin e membro comum |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T33 — Tentar excluir sem permissão |
| Requisito | R7 — HU-07 Excluir registro |
| Modo de Falha | F33 — Membro comum exclui registro alheio |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Partições de Equivalência

| Classe | Tipo | Usuário | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Válida — usuário é o autor do registro que está tentando excluir | Autor do registro | Registro marcado como deleted |
| Classe 2 | Válida — usuário é administrador do workspace, com permissão para excluir qualquer registro | Administrador | Registro marcado como deleted e registrado no AuditLog |
| Classe 3 | Inválida — usuário é membro comum do workspace e não é o autor do registro | Membro comum não autor | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Autor | Registro excluído logicamente | Excluído com status deleted | P |
| 2 | Admin | Excluído e auditado | Excluído e AuditLog gerado | P |
| 3 | Membro comum | HTTP 403 | HTTP 403 retornado | P |