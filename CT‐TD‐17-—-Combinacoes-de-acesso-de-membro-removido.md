**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-17 |
| Titulo | Combinacoes de acesso de membro removido |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF41 — Acesso de membro removido |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F41 — Membro removido acessa workspace |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario autenticado | Sim | Sim | Sim |
| Usuario e membro ativo | Sim | Nao | Nao |
| Token ainda valido | Sim | Sim | Nao |
| Acesso permitido | Sim | Nao | Nao |
| HTTP 403 retornado | Nao | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro ativo com token valido | Acesso concedido | A verificar | P |
| Regra 2 | Membro removido com token ainda valido | HTTP 403 | A verificar | P |
| Regra 3 | Membro removido com token expirado | HTTP 401 | A verificar | P |