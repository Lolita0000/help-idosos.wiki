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

### Valores de Borda:

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 149ms | Dentro do aceitável |
| No limite | 150ms | No limite aceitável |
| Acima do limite | 151ms | Fora do limite aceitável |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 149ms | Aceitável | A verificar | P |
| 2 | 150ms | No limite | A verificar | P |
| 3 | 151ms | Fora do limite | A verificar | P |