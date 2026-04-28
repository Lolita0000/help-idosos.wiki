**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-08 |
| Título | Mensagens de erro por tipo de falha |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF19 — Mensagens de erro ao usuário |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F19 — Mensagens de erro genéricas |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema exibe mensagens de erro específicas e orientativas para cada tipo de falha.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Campo obrigatório vazio | Sim | Não | Não | Não |
| Valor fora do formato | Não | Sim | Não | Não |
| Erro de autorização | Não | Não | Sim | Não |
| Erro de servidor | Não | Não | Não | Sim |
| Mensagem específica exibida | Sim | Sim | Sim | Sim |

### Casos de Teste

| Caso | Tipo de Erro | Resultado Esperado | Resultado Obtido | Estado |
|------|-------------|-------------------|------------------|--------|
| Regra 1 | Campo obrigatório vazio | Mensagem indicando campo | A verificar | P |
| Regra 2 | Formato inválido | Mensagem de formato incorreto | A verificar | P |
| Regra 3 | Sem autorização | Mensagem de acesso negado | A verificar | P |
| Regra 4 | Erro de servidor | Mensagem de erro interno | A verificar | P |