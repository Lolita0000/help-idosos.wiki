**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-17 |
| Título | Combinações de acesso de membro removido |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF41 - Acesso de membro removido |
| Requisito | R1 - HU-01 Criar workspace |
| Modo de Falha | F41 - Membro removido acessa workspace |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P - Pendente |

### Objetivo
Verificar se o sistema bloqueia corretamente o acesso de membros removidos ao workspace, mesmo quando o token JWT ainda está válido.

### Condição Inicial
Workspace "Cuidados da Vovó Rosa" com os seguintes usuários:
- `Carlos Silva` — membro ativo com token JWT válido
- `Maria Souza` — membro removido pelo administrador, mas ainda com token JWT válido em sessão ativa
- `João Antigo` — membro removido pelo administrador com token JWT já expirado

Todos os usuários tentam acessar o endpoint `GET /workspaces/VOVO-001/entries`.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário | "Carlos Silva" (membro ativo) | "Maria Souza" (membro removido) | "João Antigo" (membro removido) |
| Usuário autenticado | Sim | Sim | Sim |
| Usuário é membro ativo | Sim | Não | Não |
| Token ainda válido | Sim | Sim | Não |
| Acesso permitido | Sim | Não | Não |
| Erro retornado | Nenhum | HTTP 403 | HTTP 401 |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva (membro ativo) acessa o workspace | Acesso concedido | A verificar | P |
| Regra 2 | Maria Souza (removida, token válido) tenta acessar o workspace | HTTP 403 retornado | A verificar | P |
| Regra 3 | João Antigo (removido, token expirado) tenta acessar o workspace | HTTP 401 retornado | A verificar | P |