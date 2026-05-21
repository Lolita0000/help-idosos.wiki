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

### Objetivo
Verificar se o sistema permite a exclusão de registros apenas pelo autor ou administrador e bloqueia tentativas de membros comuns não autores.

### Condição Inicial
Workspace "Cuidados da Vovó Rosa" com os seguintes usuários cadastrados:
- `Carlos Silva` — membro comum e autor do registro `ENT-045`
- `João Admin` — administrador do workspace
- `Maria Souza` — membro comum sem autoria sobre o registro `ENT-045`

Registro previamente existente no sistema:
- ID: `ENT-045`
- Título: "Remédio da manhã"
- Categoria: "Medicação"
- Autor: `Carlos Silva`

Todos os usuários estão autenticados e tentam excluir o registro `ENT-045` via requisição `DELETE /entries/ENT-045`.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário | "Carlos Silva" (autor) | "João Admin" (administrador) | "Maria Souza" (membro comum) |
| Usuário é o autor | Sim | Não | Não |
| Usuário é administrador | Não | Sim | Não |
| Exclusão realizada | Sim | Sim | Não |
| HTTP 403 retornado | Não | Não | Sim |
| AuditLog gerado | Sim | Sim | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva exclui seu próprio registro ENT-045 | Exclusão realizada e auditada | A verificar | P |
| Regra 2 | João Admin exclui o registro ENT-045 de Carlos Silva | Exclusão realizada e auditada | A verificar | P |
| Regra 3 | Maria Souza tenta excluir o registro ENT-045 de Carlos Silva | HTTP 403 retornado | A verificar | P |