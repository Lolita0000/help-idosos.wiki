**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-08 |
| Titulo | Mensagens de erro por tipo de falha |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF19 — Mensagens de erro ao usuario |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F19 — Mensagens de erro genericas |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema exibe mensagens de erro especificas e orientativas para cada tipo de falha.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Campo obrigatorio vazio | Sim | Nao | Nao | Nao |
| Valor fora do formato | Nao | Sim | Nao | Nao |
| Erro de autorizacao | Nao | Nao | Sim | Nao |
| Erro de servidor | Nao | Nao | Nao | Sim |
| Mensagem especifica exibida | Sim | Sim | Sim | Sim |

### Casos de Teste

| Caso | Tipo de Erro | Resultado Esperado | Resultado Obtido | Estado |
|------|-------------|-------------------|------------------|--------|
| Regra 1 | Campo obrigatorio vazio | Mensagem indicando campo | A verificar | P |
| Regra 2 | Formato invalido | Mensagem de formato incorreto | A verificar | P |
| Regra 3 | Sem autorizacao | Mensagem de acesso negado | A verificar | P |
| Regra 4 | Erro de servidor | Mensagem de erro interno | A verificar | P |