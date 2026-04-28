**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-08 |
| Titulo | Resolucoes de tela nos limites de responsividade |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF18 — Responsividade em dispositivos moveis |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F18 — Interface nao responsiva |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento da interface nos limites minimos de resolucao de tela suportados.

### Valores de Borda

| Limite | Resolucao | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do minimo | 319px | Interface com problemas |
| Minimo valido | 320px | Interface funcionando |
| Resolucao padrao mobile | 360px | Interface correta |

### Casos de Teste

| Caso | Resolucao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 319px | Problemas de layout | A verificar | P |
| 2 | 320px | Interface funcionando | A verificar | P |
| 3 | 360px | Interface correta | A verificar | P |