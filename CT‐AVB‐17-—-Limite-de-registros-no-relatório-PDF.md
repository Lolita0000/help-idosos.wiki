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

### Objetivo
Verificar o comportamento do sistema nos limites de quantidade de registros incluídos no relatório PDF.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Nenhum registro disponível para o período selecionado | Sistema exibe mensagem de ausência, PDF não gerado |
| Válida inferior | Entre 1 e 100 registros | PDF gerado sem degradação de desempenho |
| Válida superior | Entre 101 e 1000 registros | PDF gerado dentro do tempo aceitável |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 0 registros | Mensagem de ausência, PDF não gerado |
| Válida inferior | 1 registro | PDF gerado |
| Válida inferior | 100 registros | PDF gerado sem degradação |
| Válida superior | 101 registros | PDF gerado em tempo aceitável |
| Válida superior | 1000 registros | PDF gerado em tempo aceitável |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de ausência | A verificar | P |
| 2 | 1 | PDF gerado | A verificar | P |
| 3 | 100 | PDF gerado normalmente | A verificar | P |
| 4 | 101 | PDF gerado em tempo aceitável | A verificar | P |
| 5 | 1000 | PDF gerado em tempo aceitável | A verificar | P |