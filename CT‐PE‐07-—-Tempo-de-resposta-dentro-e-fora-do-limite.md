**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-07 |
| Título | Tempo de resposta dentro e fora do limite de 150ms |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF16 — Desempenho das operações principais |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F16 — Desempenho acima de 150ms |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo:
Verificar se o sistema responde dentro do limite de 150ms para as operações principais.

### Partições de Equivalência

| Classe | Tipo | Tempo | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Válida — tempo de resposta dentro do limite definido pelo RNF-001 | Até 150ms | Operação dentro do limite aceitável |
| Classe 2 | Inválida — tempo de resposta acima do limite mas sem timeout | Entre 151ms e 500ms | Operação fora do limite aceitável |
| Classe 3 | Inválida — tempo de resposta com degradação crítica ou timeout | Acima de 500ms | Timeout ou degradação crítica |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 100ms | Dentro do limite | Dentro do limite | P |
| 2 | 200ms | Fora do limite | Fora do limite identificado | P |
| 3 | 600ms | Degradação crítica | Degradação identificada | P |