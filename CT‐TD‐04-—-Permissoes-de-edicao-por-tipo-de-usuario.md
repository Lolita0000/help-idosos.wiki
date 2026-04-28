**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-04 |
| Titulo | Permissoes de edicao por tipo de usuario |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF10 — Registro no AuditLog |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F10 — AuditLog incompleto |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario e o autor do registro | Sim | Nao | Nao |
| Usuario e administrador | Nao | Sim | Nao |
| Edicao permitida | Sim | Nao | Nao |
| HTTP 403 retornado | Nao | Sim | Sim |
| AuditLog registrado | Sim | Sim | Nao |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Autor edita seu proprio registro | Edicao realizada e auditada | A verificar | P |
| Regra 2 | Admin tenta editar registro alheio | HTTP 403 retornado | A verificar | P |
| Regra 3 | Membro comum edita registro alheio | HTTP 403 retornado | A verificar | P |