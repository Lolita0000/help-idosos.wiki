**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-04 |
| Titulo | Limite de registros exibidos no historico |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T36 — Visualizar historico com registros |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F8 — Historico exibe registros deletados |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento da paginacao do historico nos limites de quantidade de registros.

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Historico vazio | 0 registros | Mensagem de ausencia exibida |
| Minimo com registro | 1 registro | Registro exibido sem paginacao |
| Limite da pagina | 20 registros | Todos na mesma pagina |
| Acima do limite | 21 registros | Paginacao ativada |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de historico vazio | A verificar | P |
| 2 | 1 | Registro exibido | A verificar | P |
| 3 | 20 | Todos na primeira pagina | A verificar | P |
| 4 | 21 | Paginacao exibida | A verificar | P |