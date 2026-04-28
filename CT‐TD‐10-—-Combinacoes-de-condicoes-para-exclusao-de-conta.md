**Responsável:** Flavio Oliveira Morais Leite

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