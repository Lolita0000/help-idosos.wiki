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

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Histórico sem nenhum registro | Sistema exibe mensagem de histórico vazio |
| Válida inferior | Entre 1 e 20 registros | Registros exibidos sem paginação |
| Válida superior | Mais de 20 registros | Registros exibidos com paginação ativada |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 0 registros | Mensagem de histórico vazio |
| Inválida inferior | 1 registro | Registro exibido sem paginação |
| Válida inferior | 1 registro | Registro exibido sem paginação |
| Válida inferior | 20 registros | Todos exibidos na mesma página sem paginação |
| Válida superior | 21 registros | Paginação ativada |
| Válida superior | 22 registros | Paginação ativada |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de histórico vazio | A verificar | P |
| 2 | 1 | Registro exibido sem paginação | A verificar | P |
| 3 | 20 | Todos exibidos na primeira página sem paginação | A verificar | P |
| 4 | 21 | Paginação exibida | A verificar | P |
| 5 | 22 | Paginação exibida | A verificar | P |