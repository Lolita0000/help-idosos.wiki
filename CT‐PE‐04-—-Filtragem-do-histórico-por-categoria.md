**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-04 |
| Título | Filtragem do histórico por categoria |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T38 — Filtrar histórico por categoria |
| Requisito | R8 — HU-08 Visualizar histórico |
| Modo de Falha | F9 — Filtro por categoria incorreto |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar se o filtro por categoria exibe apenas os registros correspondentes.

### Partições de Equivalência

| Classe | Tipo | Filtro | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Válida — categoria selecionada possui registros ativos no histórico | Medicação | Exibe apenas registros de Medicação |
| Classe 2 | Válida — categoria selecionada possui registros ativos no histórico | Consulta | Exibe apenas registros de Consulta |
| Classe 3 | Válida — nenhuma categoria selecionada, filtro em branco | Sem filtro | Exibe todos os registros ativos |
| Classe 4 | Válida — categoria selecionada não possui registros ativos no histórico | Categoria sem registros | Exibe mensagem de ausência de dados |


### Casos de Teste

| Caso | Filtro | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Medicação | Apenas registros de Medicação | Exibido corretamente | P |
| 2 | Consulta | Apenas registros de Consulta | Exibido corretamente | P |
| 3 | Sem filtro | Todos os registros | Todos exibidos | P |
| 4 | Humor (sem registros) | Mensagem de ausência | Mensagem exibida | P |