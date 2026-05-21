**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-10 |
| Título | Tempo de indisponibilidade do sistema |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF24 — Monitoramento de disponibilidade |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F24 — Indisponibilidade acima do limite |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema respeita o limite de indisponibilidade de 1h45min por ano (SLA de 99,98%). 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Indisponibilidade acumulada de até 1h45min no ano | Sistema dentro do SLA de 99,98% |
| Inválida superior | Indisponibilidade acumulada acima de 1h45min no ano | Sistema em violação do SLA |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | 1h44min | Dentro do SLA |
| Válida | 1h45min | No limite do SLA |
| Inválida superior | 1h46min | Violação do SLA |
| Inválida superior | 1h47min | Violação do SLA |

### Casos de Teste

| Caso | Indisponibilidade | Resultado Esperado | Resultado Obtido | Estado |
|------|------------------|-------------------|------------------|--------|
| 1 | 1h44min | Dentro do SLA | A verificar | P |
| 2 | 1h45min | No limite do SLA | A verificar | P |
| 3 | 1h46min | Violação do SLA | A verificar | P |
| 4 | 1h47min | Violação do SLA | A verificar | P |