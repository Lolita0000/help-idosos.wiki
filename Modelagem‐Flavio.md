# Casos de Teste — Flavio Oliveira Morais Leite

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-09 — Acesso ao workspace por membro e nao membro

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
| Estado | I — Implementado |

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
| 1 | Membro ativo | Acesso permitido | Acesso concedido | A |
| 2 | Administrador | Acesso permitido | Acesso concedido | A |
| 3 | Nao membro | HTTP 403 | HTTP 403 retornado | A |
| 4 | Membro removido | HTTP 403 | HTTP 403 retornado | A |

---

## CT-PE-10 — Solicitacao de exclusao de conta por admin e membro

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-10 |
| Titulo | Solicitacao de exclusao de conta por admin e membro |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T23 — Exclusao bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusao de dados LGPD |
| Modo de Falha | F29 — Admin exclui conta sem transferir |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema bloqueia a exclusao de conta para administradores com membros ativos e permite para os demais casos.

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Membro comum sem workspace | Exclusao realizada |
| Classe 2 | Invalida | Admin com membros ativos | Bloqueado ate transferencia |
| Classe 3 | Valida | Admin sem outros membros | Exclusao realizada |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro sem workspace | Exclusao realizada | Exclusao concluida | A |
| 2 | Admin com membros | Bloqueio com aviso | Aviso exibido corretamente | A |
| 3 | Admin sem membros | Exclusao realizada | Exclusao concluida | A |

---

## CT-AVB-09 — Limite de membros por workspace

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-09 |
| Titulo | Limite de membros por workspace |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF21 — Acesso a workspace nao autorizado |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F21 — Acesso a workspace nao autorizado |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento do sistema nos limites de quantidade de membros por workspace.

### Valores de Borda

| Limite | Membros | Resultado Esperado |
|--------|---------|-------------------|
| Minimo | 1 membro (admin) | Workspace funcional |
| Limite inferior | 2 membros | Workspace funcional com colaboracao |
| Limite superior definido | 50 membros | Workspace no limite |
| Acima do limite | 51 membros | Sistema avisa sobre limite |

### Casos de Teste

| Caso | Membros | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | 1 (admin) | Workspace funcional | A verificar | C |
| 2 | 2 | Colaboracao funcionando | A verificar | C |
| 3 | 50 | No limite | A verificar | C |
| 4 | 51 | Aviso de limite | A verificar | C |

---

## CT-AVB-10 — Tempo de indisponibilidade do sistema

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-10 |
| Titulo | Tempo de indisponibilidade do sistema |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF24 — Monitoramento de disponibilidade |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F24 — Indisponibilidade acima do limite |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | C — Em construcao |

### Objetivo

Verificar se o sistema respeita o limite de indisponibilidade de 1h45min por ano (SLA de 99.98%).

### Valores de Borda

| Limite | Indisponibilidade | Resultado Esperado |
|--------|------------------|-------------------|
| Abaixo do limite anual | 1h44min | Dentro do SLA de 99.98% |
| No limite | 1h45min | No limite do SLA |
| Acima do limite | 1h46min | Violacao do SLA |

### Casos de Teste

| Caso | Indisponibilidade | Resultado Esperado | Resultado Obtido | Estado |
|------|------------------|-------------------|------------------|--------|
| 1 | 1h44min | Dentro do SLA | A verificar | C |
| 2 | 1h45min | No limite do SLA | A verificar | C |
| 3 | 1h46min | Violacao do SLA | A verificar | C |

---

## CT-TD-09 — Combinacoes de papel e permissao de acesso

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

---

## CT-TD-10 — Combinacoes de condicoes para exclusao de conta

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-10 |
| Titulo | Combinacoes de condicoes para exclusao de conta |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T21 — Solicitar exclusao de dados com confirmacao |
| Requisito | R5 — HU-05 Solicitar exclusao de dados LGPD |
| Modo de Falha | F28 — LGPD dados incompletos |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo

Verificar todas as combinacoes de condicoes que afetam o fluxo de exclusao de conta.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Usuario confirma exclusao | Sim | Nao | Sim | Sim |
| Usuario e admin com membros | Nao | Nao | Sim | Nao |
| Administracao transferida | Nao | Nao | Sim | Nao |
| Exclusao realizada | Sim | Nao | Sim | Nao |
| Aviso ou cancelamento exibido | Nao | Sim | Nao | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro confirma exclusao | Conta excluida | A verificar | P |
| Regra 2 | Usuario cancela exclusao | Nenhuma alteracao | A verificar | P |
| Regra 3 | Admin com membros apos transferencia | Conta excluida | A verificar | P |
| Regra 4 | Admin com membros sem transferencia | Aviso de bloqueio | A verificar | P |
