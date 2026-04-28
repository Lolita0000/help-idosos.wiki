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

### Valores de Borda

| Limite | Diferença | Resultado Esperado |
|--------|-----------|-------------------|
| Timestamp do cliente igual ao servidor | 0 segundos de diferença | Coincidência aceita |
| Timestamp manipulado para futuro | +1 ano | Sistema usa timestamp do servidor |
| Timestamp manipulado para passado | -1 ano | Sistema usa timestamp do servidor |

### Casos de Teste

| Caso | Timestamp enviado | Resultado Esperado | Resultado Obtido | Estado |
|------|------------------|-------------------|------------------|--------|
| 1 | Atual correto | Timestamp do servidor usado | A verificar | P |
| 2 | Data futura (+1 ano) | Ignorado e substituído pelo servidor | A verificar | P |
| 3 | Data passada (-1 ano) | Ignorado e substituído pelo servidor | A verificar | P |