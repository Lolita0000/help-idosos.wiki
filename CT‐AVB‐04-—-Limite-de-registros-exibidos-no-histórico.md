**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-04 |
| Título | Limite de registros exibidos no histórico |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T36 — Visualizar histórico com registros |
| Requisito | R8 — HU-08 Visualizar histórico |
| Modo de Falha | F8 — Histórico exibe registros deletados |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento da paginação do histórico nos limites de quantidade de registros. 

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Histórico vazio | 0 registros | Mensagem de ausência exibida |
| Mínimo com registro | 1 registro | Registro exibido sem paginação |
| Limite da página | 20 registros | Todos na mesma página |
| Acima do limite | 21 registros | Paginação ativada |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de histórico vazio | A verificar | P |
| 2 | 1 | Registro exibido | A verificar | P |
| 3 | 20 | Todos na primeira página | A verificar | P |
| 4 | 21 | Paginação exibida | A verificar | P |