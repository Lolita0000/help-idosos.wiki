**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-07 |
| Titulo | Limite de 150ms no tempo de resposta |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF16 — Desempenho das operacoes principais |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F16 — Desempenho acima de 150ms |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema exatamente no limite de 150ms de tempo de resposta.

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 149ms | Dentro do aceitavel |
| No limite | 150ms | No limite aceitavel |
| Acima do limite | 151ms | Fora do limite aceitavel |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 149ms | Aceitavel | A verificar | P |
| 2 | 150ms | No limite | A verificar | P |
| 3 | 151ms | Fora do limite | A verificar | P |