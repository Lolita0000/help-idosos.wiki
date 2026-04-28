**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-13 |
| Titulo | Combinacoes de autor e permissao de edicao |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF31 — Edicao por nao-autor |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F31 — Edicao por nao-autor |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario e o autor | Sim | Nao | Nao |
| Usuario e administrador | Nao | Sim | Nao |
| Edicao realizada | Sim | Nao | Nao |
| HTTP 403 retornado | Nao | Sim | Sim |
| AuditLog gerado | Sim | Nao | Nao |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Autor edita proprio registro | Edicao realizada e auditada | A verificar | P |
| Regra 2 | Admin tenta editar registro alheio | HTTP 403 | A verificar | P |
| Regra 3 | Membro comum edita registro alheio | HTTP 403 | A verificar | P |