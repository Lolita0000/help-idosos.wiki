**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-11 |
| Título | Combinações de campos na criação de workspace |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T2 — Criar workspace sem sujeito |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsável | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinações de preenchimento dos campos obrigatórios na criação do workspace.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Nome do workspace preenchido | Sim | Sim | Não | Não |
| Nome do sujeito preenchido | Sim | Não | Sim | Não |
| Workspace criado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Workspace criado | A verificar | P |
| Regra 2 | Sem sujeito | Erro no campo sujeito | A verificar | P |
| Regra 3 | Sem nome | Erro no campo nome | A verificar | P |
| Regra 4 | Todos vazios | Erros em todos os campos | A verificar | P |