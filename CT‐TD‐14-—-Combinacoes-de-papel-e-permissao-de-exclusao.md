**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-14 |
| Titulo | Combinacoes de papel e permissao de exclusao |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF33 — Exclusao por membro sem permissao |
| Requisito | R7 — HU-07 Excluir registro |
| Modo de Falha | F33 — Membro comum exclui registro alheio |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario e o autor | Sim | Nao | Nao |
| Usuario e administrador | Nao | Sim | Nao |
| Exclusao realizada | Sim | Sim | Nao |
| HTTP 403 retornado | Nao | Nao | Sim |
| AuditLog gerado | Sim | Sim | Nao |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Autor exclui proprio registro | Exclusao realizada e auditada | A verificar | P |
| Regra 2 | Admin exclui qualquer registro | Exclusao realizada e auditada | A verificar | P |
| Regra 3 | Membro comum exclui registro alheio | HTTP 403 | A verificar | P |