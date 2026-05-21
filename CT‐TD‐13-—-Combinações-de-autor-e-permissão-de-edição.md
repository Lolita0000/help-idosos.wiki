**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-13 |
| Título | Combinações de autor e permissão de edição |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF31 - Edição por não-autor |
| Requisito | R6 - HU-06 Editar registro |
| Modo de Falha | F31 - Edição por não-autor |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P - Pendente |

### Objetivo
Verificar se o sistema permite a edição de registros apenas pelo autor e bloqueia tentativas de administradores e membros comuns não autores.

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

Todos os usuários estão autenticados e tentam editar o registro `ENT-045` via requisição `PUT /entries/ENT-045`.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário | "Carlos Silva" (autor) | "João Admin" (administrador) | "Maria Souza" (membro comum) |
| Usuário é o autor | Sim | Não | Não |
| Usuário é administrador | Não | Sim | Não |
| Edição realizada | Sim | Não | Não |
| HTTP 403 retornado | Não | Sim | Sim |
| AuditLog gerado | Sim | Não | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva edita seu próprio registro ENT-045 | Edição realizada e auditada | A verificar | P |
| Regra 2 | João Admin tenta editar registro ENT-045 de Carlos Silva | HTTP 403 retornado | A verificar | P |
| Regra 3 | Maria Souza tenta editar registro ENT-045 de Carlos Silva | HTTP 403 retornado | A verificar | P |