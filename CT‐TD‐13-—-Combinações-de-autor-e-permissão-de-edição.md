**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-13 |
| Título | Combinações de autor e permissão de edição |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF31 — Edição por não-autor |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F31 — Edição por não-autor |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário é o autor | Sim | Não | Não |
| Usuário é administrador | Não | Sim | Não |
| Edição realizada | Sim | Não | Não |
| HTTP 403 retornado | Não | Sim | Sim |
| AuditLog gerado | Sim | Não | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Autor edita próprio registro | Edição realizada e auditada | A verificar | P |
| Regra 2 | Admin tenta editar registro alheio | HTTP 403 | A verificar | P |
| Regra 3 | Membro comum edita registro alheio | HTTP 403 | A verificar | P |