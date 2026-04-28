**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-04 |
| Titulo | Filtragem do historico por categoria |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T38 — Filtrar historico por categoria |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F9 — Filtro por categoria incorreto |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar se o filtro por categoria exibe apenas os registros correspondentes.

### Particoes de Equivalencia

| Classe | Tipo | Filtro | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Valida | Medicacao | Exibe apenas registros de Medicacao |
| Classe 2 | Valida | Consulta | Exibe apenas registros de Consulta |
| Classe 3 | Valida | Sem filtro | Exibe todos os registros ativos |
| Classe 4 | Valida | Categoria sem registros | Exibe mensagem de ausencia de dados |

### Casos de Teste

| Caso | Filtro | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Medicacao | Apenas registros de Medicacao | Exibido corretamente | P |
| 2 | Consulta | Apenas registros de Consulta | Exibido corretamente | P |
| 3 | Sem filtro | Todos os registros | Todos exibidos | P |
| 4 | Humor (sem registros) | Mensagem de ausencia | Mensagem exibida | P |