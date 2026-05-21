**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-14 |
| Título | Verificação do timestamp gerado pelo servidor |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF35 — Timestamp gerado pelo servidor |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F35 — Timestamp manipulado pelo cliente |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema ignora o timestamp enviado pelo cliente e utiliza sempre o timestamp gerado pelo servidor.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Timestamp do cliente coincide com o do servidor | Sistema registra o timestamp do servidor |
| Inválida superior | Timestamp do cliente manipulado para data futura | Sistema ignora e usa o timestamp do servidor |
| Inválida inferior | Timestamp do cliente manipulado para data passada | Sistema ignora e usa o timestamp do servidor |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | 0 segundos de diferença | Timestamp do servidor registrado |
| Válida | +1 segundo de diferença | Timestamp do servidor registrado |
| Inválida superior | +1 ano de diferença | Timestamp do servidor registrado |
| Inválida superior | +2 anos de diferença | Timestamp do servidor registrado |
| Inválida inferior | -1 ano de diferença | Timestamp do servidor registrado |
| Inválida inferior | -2 anos de diferença | Timestamp do servidor registrado |

### Casos de Teste

| Caso | Timestamp enviado | Resultado Esperado | Resultado Obtido | Estado |
|------|------------------|-------------------|------------------|--------|
| 1 | Atual correto | Timestamp do servidor usado | A verificar | P |
| 2 | +1 segundo | Timestamp do servidor usado | A verificar | P |
| 3 | Data futura (+1 ano) | Ignorado, substituído pelo servidor | A verificar | P |
| 4 | Data futura (+2 anos) | Ignorado, substituído pelo servidor | A verificar | P |
| 5 | Data passada (-1 ano) | Ignorado, substituído pelo servidor | A verificar | P |
| 6 | Data passada (-2 anos) | Ignorado, substituído pelo servidor | A verificar | P |