**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-14 |
| Titulo | Verificacao do timestamp gerado pelo servidor |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF35 — Timestamp gerado pelo servidor |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F35 — Timestamp manipulado pelo cliente |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Diferenca | Resultado Esperado |
|--------|-----------|-------------------|
| Timestamp do cliente igual ao servidor | 0 segundos de diferenca | Coincidencia aceita |
| Timestamp manipulado para futuro | +1 ano | Sistema usa timestamp do servidor |
| Timestamp manipulado para passado | -1 ano | Sistema usa timestamp do servidor |

### Casos de Teste

| Caso | Timestamp enviado | Resultado Esperado | Resultado Obtido | Estado |
|------|------------------|-------------------|------------------|--------|
| 1 | Atual correto | Timestamp do servidor usado | A verificar | P |
| 2 | Data futura (+1 ano) | Ignorado e substituido pelo servidor | A verificar | P |
| 3 | Data passada (-1 ano) | Ignorado e substituido pelo servidor | A verificar | P |