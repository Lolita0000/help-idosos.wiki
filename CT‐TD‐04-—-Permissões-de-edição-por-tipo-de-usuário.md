**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-04 |
| Título | Permissões de edição por tipo de usuário |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF10 - Registro no AuditLog |
| Requisito | R6 - HU-06 Editar registro |
| Modo de Falha | F10 - AuditLog incompleto |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P - Pendente |

### Objetivo
Verificar se o sistema permite a edição de registros apenas pelo autor e registra corretamente no AuditLog, bloqueando tentativas de outros usuários.

### Condição Inicial
Usuário autenticado no workspace "Cuidados da Vovó Rosa". O registro "Administração de insulina" foi criado por "Carlos Silva". Os três cenários testam usuários diferentes tentando editar esse mesmo registro.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário | "Carlos Silva" (autor do registro) | "João Admin" (administrador) | "Maria Souza" (membro comum) |
| Usuário é o autor do registro | Sim | Não | Não |
| Usuário é administrador | Não | Sim | Não |
| Edição permitida | Sim | Não | Não |
| HTTP 403 retornado | Não | Sim | Sim |
| AuditLog registrado | Sim | Não | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva edita seu próprio registro | Edição realizada e auditada | A verificar | P |
| Regra 2 | João Admin tenta editar registro de Carlos Silva | HTTP 403 retornado | A verificar | P |
| Regra 3 | Maria Souza tenta editar registro de Carlos Silva | HTTP 403 retornado | A verificar | P |