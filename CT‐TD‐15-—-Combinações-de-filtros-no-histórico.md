**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-15 |
| Título | Combinações de filtros no histórico |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T38 — Filtrar histórico por categoria |
| Requisito | R8 — HU-08 Visualizar histórico |
| Modo de Falha | F9 — Filtro por categoria incorreto |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Filtro por categoria aplicado | Sim | Não | Sim | Não |
| Filtro por autor aplicado | Não | Sim | Sim | Não |
| Registros encontrados | Sim | Sim | Sim | Sim |
| Lista filtrada exibida | Sim | Sim | Sim | Não |
| Todos os registros exibidos | Não | Não | Não | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Filtro por categoria apenas | Apenas registros da categoria | A verificar | P |
| Regra 2 | Filtro por autor apenas | Apenas registros do autor | A verificar | P |
| Regra 3 | Filtro por categoria e autor | Registros de ambos | A verificar | P |
| Regra 4 | Sem filtros | Todos os registros ativos | A verificar | P |