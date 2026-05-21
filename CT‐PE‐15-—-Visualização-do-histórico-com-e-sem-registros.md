**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-15 |
| Título | Visualização do histórico com e sem registros |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T36 — Visualizar histórico com registros |
| Requisito | R8 — HU-08 Visualizar histórico |
| Modo de Falha | F8 — Histórico exibe registros deletados |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Partições de Equivalência

| Classe | Tipo | Situação | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Válida — workspace possui registros com status ativo | Workspace com registros ativos | Lista de registros exibida |
| Classe 2 | Válida — workspace não possui nenhum registro ativo | Workspace sem registros | Mensagem de histórico vazio |
| Classe 3 | Inválida — registro possui status deleted e não deve ser exibido no histórico | Registro com status deleted | Não aparece no histórico |
| Classe 4 | Inválida — usuário não autenticado ou sem vínculo com o workspace tenta acessar o histórico | Usuário não membro | HTTP 401 retornado |


### Casos de Teste

| Caso | Situação | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Com registros ativos | Lista exibida | Lista exibida | P |
| 2 | Sem registros | Mensagem de vazio | Mensagem exibida | P |
| 3 | Registros deletados | Não aparecem | Não exibidos | P |
| 4 | Não membro | HTTP 401 | HTTP 401 retornado | P |