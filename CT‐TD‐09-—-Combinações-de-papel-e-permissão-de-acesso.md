**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-09 |
| Título | Combinações de papel e permissão de acesso ao workspace |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF21 — Acesso a workspace não autorizado |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F21 — Acesso a workspace não autorizado |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar todas as combinações de papel de usuário e resultado de acesso ao workspace.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Usuário autenticado | Sim | Sim | Sim | Não |
| Usuário é membro do workspace | Sim | Não | Sim | Sim |
| Usuário é administrador | Não | Não | Sim | Não |
| Acesso permitido | Sim | Não | Sim | Não |
| HTTP 403 retornado | Não | Sim | Não | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro comum autenticado | Acesso concedido | A verificar | P |
| Regra 2 | Usuário autenticado mas não membro | HTTP 403 | A verificar | P |
| Regra 3 | Administrador autenticado | Acesso concedido | A verificar | P |
| Regra 4 | Não autenticado | HTTP 401 | A verificar | P |