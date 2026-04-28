**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-08 |
| Titulo | Interface em diferentes resolucoes de tela |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF18 — Responsividade em dispositivos moveis |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F18 — Interface nao responsiva |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar se a interface do sistema se adapta corretamente a diferentes resolucoes de tela.

### Particoes de Equivalencia

| Classe | Tipo | Resolucao | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | 1920x1080 (desktop) | Interface correta |
| Classe 2 | Valida | 768x1024 (tablet) | Interface responsiva |
| Classe 3 | Valida | 360x640 (mobile) | Interface responsiva |
| Classe 4 | Invalida | Abaixo de 320px | Interface pode ter problemas |

### Casos de Teste

| Caso | Resolucao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 1920x1080 | Interface correta | Interface correta | P |
| 2 | 768x1024 | Interface responsiva | Interface responsiva | P |
| 3 | 360x640 | Interface responsiva | Interface responsiva | P |
| 4 | 280x600 | Problemas de layout | A verificar | P |