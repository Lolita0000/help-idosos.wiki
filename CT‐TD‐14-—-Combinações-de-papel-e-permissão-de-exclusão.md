**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-14 |
| Título | Combinações de papel e permissão de exclusão |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF33 - Exclusão por membro sem permissão |
| Requisito | R7 - HU-07 Excluir registro |
| Modo de Falha | F33 - Membro comum exclui registro alheio |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P - Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário é o autor | Sim | Não | Não |
| Usuário é administrador | Não | Sim | Não |
| Exclusão realizada | Sim | Sim | Não |
| HTTP 403 retornado | Não | Não | Sim |
| AuditLog gerado | Sim | Sim | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Autor exclui próprio registro | Exclusão realizada e auditada | A verificar | P |
| Regra 2 | Admin exclui qualquer registro | Exclusão realizada e auditada | A verificar | P |
| Regra 3 | Membro comum exclui registro alheio | HTTP 403 | A verificar | P |