**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-09 |
| Titulo | Combinacoes de papel e permissao de acesso ao workspace |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF21 — Acesso a workspace nao autorizado |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F21 — Acesso a workspace nao autorizado |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar todas as combinacoes de papel de usuario e resultado de acesso ao workspace.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Usuario autenticado | Sim | Sim | Sim | Nao |
| Usuario e membro do workspace | Sim | Nao | Sim | Sim |
| Usuario e administrador | Nao | Nao | Sim | Nao |
| Acesso permitido | Sim | Nao | Sim | Nao |
| HTTP 403 retornado | Nao | Sim | Nao | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro comum autenticado | Acesso concedido | A verificar | P |
| Regra 2 | Usuario autenticado mas nao membro | HTTP 403 | A verificar | P |
| Regra 3 | Administrador autenticado | Acesso concedido | A verificar | P |
| Regra 4 | Nao autenticado | HTTP 401 | A verificar | P |