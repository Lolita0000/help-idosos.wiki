**Responsável:** Jair Ramos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-12 |
| Titulo | Combinacoes de papel na exclusao de conta LGPD |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T23 — Exclusao bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusao de dados LGPD |
| Modo de Falha | F29 — Admin sem transferencia |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema para diferentes combinacoes de papel de usuario no fluxo de exclusao de conta.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario e administrador | Nao | Sim | Sim |
| Workspace tem membros ativos | Nao | Sim | Nao |
| Exclusao realizada | Sim | Nao | Sim |
| Aviso de transferencia exibido | Nao | Sim | Nao |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro comum solicita exclusao | Conta excluida | A verificar | P |
| Regra 2 | Admin com membros solicita exclusao | Aviso e bloqueio | A verificar | P |
| Regra 3 | Admin sem membros solicita exclusao | Conta excluida | A verificar | P |