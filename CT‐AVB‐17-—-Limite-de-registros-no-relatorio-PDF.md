**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-17 |
| Titulo | Limite de registros no relatorio PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T41 — Gerar PDF com registros disponiveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Minimo | 0 registros | Mensagem de ausencia |
| Minimo com conteudo | 1 registro | PDF gerado |
| Volume normal | 100 registros | PDF gerado sem degradacao |
| Volume alto | 1000 registros | PDF gerado com tempo aceitavel |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de ausencia | A verificar | P |
| 2 | 1 | PDF gerado | A verificar | P |
| 3 | 100 | PDF gerado normalmente | A verificar | P |
| 4 | 1000 | PDF gerado em tempo aceitavel | A verificar | P |