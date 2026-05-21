**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-08 |
| Título | Resoluções de tela nos limites de responsividade |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF18 — Responsividade em dispositivos móveis |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F18 — Interface não responsiva |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo:
Verificar o comportamento da interface nos limites mínimos de resolução de tela suportados. 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Resolução abaixo de 320px | Interface apresenta problemas de layout |
| Válida | Resolução de 320px ou acima | Interface funciona corretamente |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 318px | Problemas de layout |
| Inválida inferior | 319px | Problemas de layout |
| Válida | 320px | Interface funcionando |
| Válida | 321px | Interface funcionando |

### Casos de Teste

| Caso | Resolução | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 318px | Problemas de layout | A verificar | P |
| 2 | 319px | Problemas de layout | A verificar | P |
| 3 | 320px | Interface funcionando | A verificar | P |
| 4 | 321px | Interface funcionando | A verificar | P |