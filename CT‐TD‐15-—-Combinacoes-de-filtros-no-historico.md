**Responsável:** Leticia Rodrigues de Souza

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-15 |
| Titulo | Combinacoes de filtros no historico |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T38 — Filtrar historico por categoria |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F9 — Filtro por categoria incorreto |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Filtro por categoria aplicado | Sim | Nao | Sim | Nao |
| Filtro por autor aplicado | Nao | Sim | Sim | Nao |
| Registros encontrados | Sim | Sim | Sim | Sim |
| Lista filtrada exibida | Sim | Sim | Sim | Nao |
| Todos os registros exibidos | Nao | Nao | Nao | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Filtro por categoria apenas | Apenas registros da categoria | A verificar | P |
| Regra 2 | Filtro por autor apenas | Apenas registros do autor | A verificar | P |
| Regra 3 | Filtro por categoria e autor | Registros de ambos | A verificar | P |
| Regra 4 | Sem filtros | Todos os registros ativos | A verificar | P |