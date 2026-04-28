**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-14 |
| Titulo | Exclusao de registro por autor admin e membro comum |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T33 — Tentar excluir sem permissao |
| Requisito | R7 — HU-07 Excluir registro |
| Modo de Falha | F33 — Membro comum exclui registro alheio |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Autor do registro | Registro marcado como deleted |
| Classe 2 | Valida | Administrador | Registro marcado como deleted e auditado |
| Classe 3 | Invalida | Membro comum nao autor | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Autor | Registro excluido logicamente | Excluido com status deleted | P |
| 2 | Admin | Excluido e auditado | Excluido e AuditLog gerado | P |
| 3 | Membro comum | HTTP 403 | HTTP 403 retornado | P |