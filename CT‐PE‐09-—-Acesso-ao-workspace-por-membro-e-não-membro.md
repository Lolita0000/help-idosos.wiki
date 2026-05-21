**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-09 |
| Título | Acesso ao workspace por membro e não membro |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF21 — Acesso a workspace não autorizado |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F21 — Acesso a workspace não autorizado |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema permite acesso apenas a membros ativos do workspace e bloqueia usuários não autorizados.

### Partições de Equivalência

| Classe | Tipo | Usuário | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Válida — usuário possui vínculo ativo como membro do workspace | Membro ativo do workspace | Acesso permitido |
| Classe 2 | Válida — usuário possui vínculo ativo como administrador do workspace | Administrador do workspace | Acesso permitido |
| Classe 3 | Inválida — usuário autenticado mas sem vínculo com o workspace | Usuário não membro | HTTP 403 retornado |
| Classe 4 | Inválida — usuário teve seu vínculo com o workspace removido | Membro removido | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | Acesso permitido | Acesso concedido | P |
| 2 | Administrador | Acesso permitido | Acesso concedido | P |
| 3 | Não membro | HTTP 403 | HTTP 403 retornado | P |
| 4 | Membro removido | HTTP 403 | HTTP 403 retornado | P |