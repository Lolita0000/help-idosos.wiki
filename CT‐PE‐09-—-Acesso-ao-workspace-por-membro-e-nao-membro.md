**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-09 |
| Titulo | Acesso ao workspace por membro e nao membro |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF21 — Acesso a workspace nao autorizado |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F21 — Acesso a workspace nao autorizado |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema permite acesso apenas a membros ativos do workspace e bloqueia usuarios nao autorizados.

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Membro ativo do workspace | Acesso permitido |
| Classe 2 | Valida | Administrador do workspace | Acesso permitido |
| Classe 3 | Invalida | Usuario nao membro | HTTP 403 retornado |
| Classe 4 | Invalida | Membro removido | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | Acesso permitido | Acesso concedido | P |
| 2 | Administrador | Acesso permitido | Acesso concedido | P |
| 3 | Nao membro | HTTP 403 | HTTP 403 retornado | P |
| 4 | Membro removido | HTTP 403 | HTTP 403 retornado | P |