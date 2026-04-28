**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-18 |
| Titulo | Combinacoes de carga e desempenho do sistema |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF43 — Carga com 1000 usuarios simultaneos |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F43 — Escalabilidade insuficiente |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuarios simultaneos ate 100 | Sim | Nao | Nao |
| Usuarios simultaneos ate 1000 | Nao | Sim | Nao |
| Usuarios simultaneos acima de 1000 | Nao | Nao | Sim |
| Tempo de resposta dentro do limite | Sim | Sim | Nao |
| Degradacao de desempenho | Nao | Nao | Sim |

### Casos de Teste

| Caso | Usuarios | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| Regra 1 | Ate 100 | Tempo dentro do limite | A verificar | P |
| Regra 2 | Ate 1000 | Tempo dentro do limite | A verificar | P |
| Regra 3 | Acima de 1000 | Degradacao identificada | A verificar | P |