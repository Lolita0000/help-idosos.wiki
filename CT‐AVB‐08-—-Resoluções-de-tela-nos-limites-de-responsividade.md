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

### Valores de Borda:

| Limite | Resolução | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do mínimo | 319px | Interface com problemas |
| Mínimo válido | 320px | Interface funcionando |
| Resolução padrão mobile | 360px | Interface correta |

### Casos de Teste

| Caso | Resolução | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 319px | Problemas de layout | A verificar | P |
| 2 | 320px | Interface funcionando | A verificar | P |
| 3 | 360px | Interface correta | A verificar | P |