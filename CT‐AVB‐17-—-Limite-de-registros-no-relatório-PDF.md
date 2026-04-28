**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-17 |
| Título | Limite de registros no relatório PDF |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T41 — Gerar PDF com registros disponíveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Mínimo | 0 registros | Mensagem de ausência |
| Mínimo com conteúdo | 1 registro | PDF gerado |
| Volume normal | 100 registros | PDF gerado sem degradação |
| Volume alto | 1000 registros | PDF gerado com tempo aceitável |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de ausência | A verificar | P |
| 2 | 1 | PDF gerado | A verificar | P |
| 3 | 100 | PDF gerado normalmente | A verificar | P |
| 4 | 1000 | PDF gerado em tempo aceitável | A verificar | P |