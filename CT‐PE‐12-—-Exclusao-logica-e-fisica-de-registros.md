**Responsável:** Jair Ramos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-12 |
| Titulo | Exclusao logica e fisica de registros |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF27 — Exclusao logica de registros |
| Requisito | R7 — HU-07 Excluir registro |
| Modo de Falha | F27 — Exclusao fisica em vez de logica |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema realiza exclusao logica (soft-delete) em vez de exclusao fisica dos registros.

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Exclusao pelo autor | Status deleted no banco e sumo do historico |
| Classe 2 | Valida | Exclusao pelo admin | Status deleted no banco e registro no AuditLog |
| Classe 3 | Invalida | Exclusao fisica detectada | Registro removido fisicamente: falha |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| 1 | Autor exclui | Status deleted no banco | Status correto no banco | P |
| 2 | Admin exclui | Status deleted e AuditLog | Ambos corretos | P |
| 3 | Verificacao banco | Sem remocao fisica | Nenhum DELETE fisico encontrado | P |