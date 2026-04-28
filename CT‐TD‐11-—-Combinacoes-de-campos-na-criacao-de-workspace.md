**Responsável:** Jair Ramos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-11 |
| Titulo | Combinacoes de campos na criacao de workspace |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T2 — Criar workspace sem sujeito |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinacoes de preenchimento dos campos obrigatorios na criacao do workspace.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Nome do workspace preenchido | Sim | Sim | Nao | Nao |
| Nome do sujeito preenchido | Sim | Nao | Sim | Nao |
| Workspace criado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Workspace criado | A verificar | P |
| Regra 2 | Sem sujeito | Erro no campo sujeito | A verificar | P |
| Regra 3 | Sem nome | Erro no campo nome | A verificar | P |
| Regra 4 | Todos vazios | Erros em todos os campos | A verificar | P |