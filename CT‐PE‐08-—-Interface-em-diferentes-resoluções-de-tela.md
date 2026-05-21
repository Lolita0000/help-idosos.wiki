**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-08 |
| Título | Interface em diferentes resoluções de tela |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF18 — Responsividade em dispositivos móveis |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F18 — Interface não responsiva |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar se a interface do sistema se adapta corretamente a diferentes resoluções de tela.

### Partições de Equivalência

| Classe | Tipo | Resolução | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Válida — resolução de desktop acima do mínimo suportado | 1920x1080 (desktop) | Interface correta |
| Classe 2 | Válida — resolução de tablet acima do mínimo suportado | 768x1024 (tablet) | Interface responsiva |
| Classe 3 | Válida — resolução de mobile igual ao mínimo suportado de 320px | 360x640 (mobile) | Interface responsiva |
| Classe 4 | Inválida — resolução abaixo do mínimo suportado de 320px de largura | Abaixo de 320px | Interface apresenta problemas de layout |

### Casos de Teste:

| Caso | Resolução | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 1920x1080 | Interface correta | Interface correta | P |
| 2 | 768x1024 | Interface responsiva | Interface responsiva | P |
| 3 | 360x640 | Interface responsiva | Interface responsiva | P |
| 4 | 280x600 | Problemas de layout | A verificar | P |