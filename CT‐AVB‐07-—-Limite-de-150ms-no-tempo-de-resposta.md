**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-07 |
| Título | Limite de 150ms no tempo de resposta |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF16 — Desempenho das operações principais |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F16 — Desempenho acima de 150ms |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema exatamente no limite de 150ms de tempo de resposta.    

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Tempo de resposta de até 150ms | Sistema responde dentro do limite aceitável |
| Inválida superior | Tempo de resposta acima de 150ms | Sistema responde fora do limite aceitável |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | 149ms | Dentro do limite aceitável |
| Válida | 150ms | No limite aceitável |
| Inválida superior | 151ms | Fora do limite aceitável |
| Inválida superior | 152ms | Fora do limite aceitável |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 149ms | Dentro do limite aceitável | A verificar | P |
| 2 | 150ms | No limite aceitável | A verificar | P |
| 3 | 151ms | Fora do limite aceitável | A verificar | P |
| 4 | 152ms | Fora do limite aceitável | A verificar | P |