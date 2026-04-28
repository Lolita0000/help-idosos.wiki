**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-10 |
| Título | Combinações de condições para exclusão de conta |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T21 — Solicitar exclusão de dados com confirmação |
| Requisito | R5 — HU-05 Solicitar exclusão de dados LGPD |
| Modo de Falha | F28 — LGPD dados incompletos |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar todas as combinações de condições que afetam o fluxo de exclusão de conta.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Usuário confirma exclusão | Sim | Não | Sim | Sim |
| Usuário é admin com membros | Não | Não | Sim | Não |
| Administração transferida | Não | Não | Sim | Não |
| Exclusão realizada | Sim | Não | Sim | Não |
| Aviso ou cancelamento exibido | Não | Sim | Não | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro confirma exclusão | Conta excluída | A verificar | P |
| Regra 2 | Usuário cancela exclusão | Nenhuma alteração | A verificar | P |
| Regra 3 | Admin com membros após transferência | Conta excluída | A verificar | P |
| Regra 4 | Admin com membros sem transferência | Aviso de bloqueio | A verificar | P |