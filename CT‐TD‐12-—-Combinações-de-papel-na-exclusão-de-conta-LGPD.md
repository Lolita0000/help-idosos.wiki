**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-12 |
| Título | Combinações de papel na exclusão de conta LGPD |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T23 — Exclusão bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusão de dados LGPD |
| Modo de Falha | F29 — Admin sem transferência |
| Responsável | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema para diferentes combinações de papel de usuário no fluxo de exclusão de conta.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário é administrador | Não | Sim | Sim |
| Workspace tem membros ativos | Não | Sim | Não |
| Exclusão realizada | Sim | Não | Sim |
| Aviso de transferência exibido | Não | Sim | Não |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro comum solicita exclusão | Conta excluída | A verificar | P |
| Regra 2 | Admin com membros solicita exclusão | Aviso e bloqueio | A verificar | P |
| Regra 3 | Admin sem membros solicita exclusão | Conta excluída | A verificar | P |