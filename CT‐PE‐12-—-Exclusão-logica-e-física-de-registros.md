**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-12 |
| Título | Exclusão lógica e física de registros |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF27 — Exclusão lógica de registros |
| Requisito | R7 — HU-07 Excluir registro |
| Modo de Falha | F27 — Exclusão física em vez de lógica |
| Responsável | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema realiza exclusão lógica (soft-delete) em vez de exclusão física dos registros.

### Partições de Equivalência

| Classe | Tipo | Situação | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Válida | Exclusão pelo autor | Status deleted no banco e sumiço do histórico |
| Classe 2 | Válida | Exclusão pelo admin | Status deleted no banco e registro no AuditLog |
| Classe 3 | Inválida | Exclusão física detectada | Registro removido fisicamente: falha |

### Casos de Teste

| Caso | Situação | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| 1 | Autor exclui | Status deleted no banco | Status correto no banco | P |
| 2 | Admin exclui | Status deleted e AuditLog | Ambos corretos | P |
| 3 | Verificação banco | Sem remoção física | Nenhum DELETE físico encontrado | P |