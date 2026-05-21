**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-09 |
| Título | Combinações de papel e permissão de acesso ao workspace |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF21 - Acesso a workspace não autorizado |
| Requisito | R1 - HU-01 Criar workspace |
| Modo de Falha | F21 - Acesso a workspace não autorizado |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P - Pendente |

### Objetivo
Verificar todas as combinações de papel de usuário e resultado de acesso ao workspace.

### Condição Inicial
Workspace "Cuidados da Vovó Rosa" previamente cadastrado no sistema com os seguintes usuários:
- `Carlos Silva` — membro comum do workspace
- `João Admin` — administrador do workspace
- `Maria Souza` — usuária autenticada mas sem vínculo com o workspace
- Tentativa de acesso sem token JWT — usuário não autenticado

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Usuário | "Carlos Silva" | "Maria Souza" | "João Admin" | Sem token JWT |
| Usuário autenticado | Sim | Sim | Sim | Não |
| Usuário é membro do workspace | Sim | Não | Sim | Não se aplica |
| Usuário é administrador | Não | Não | Sim | Não se aplica |
| Acesso permitido | Sim | Não | Sim | Não |
| Erro retornado | Nenhum | HTTP 403 | Nenhum | HTTP 401 |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva (membro comum) acessa o workspace | Acesso concedido | A verificar | P |
| Regra 2 | Maria Souza (não membro) tenta acessar o workspace | HTTP 403 retornado | A verificar | P |
| Regra 3 | João Admin (administrador) acessa o workspace | Acesso concedido | A verificar | P |
| Regra 4 | Requisição sem token JWT tenta acessar o workspace | HTTP 401 retornado | A verificar | P |