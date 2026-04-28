**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-04 |
| Título | Permissões de edição por tipo de usuário |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF10 — Registro no AuditLog |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F10 — AuditLog incompleto |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário é o autor do registro | Sim | Não | Não |
| Usuário é administrador | Não | Sim | Não |
| Edição permitida | Sim | Não | Não |
| HTTP 403 retornado | Não | Sim | Sim |
| AuditLog registrado | Sim | Sim | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Autor edita seu próprio registro | Edição realizada e auditada | A verificar | P |
| Regra 2 | Admin tenta editar registro alheio | HTTP 403 retornado | A verificar | P |
| Regra 3 | Membro comum edita registro alheio | HTTP 403 retornado | A verificar | P |