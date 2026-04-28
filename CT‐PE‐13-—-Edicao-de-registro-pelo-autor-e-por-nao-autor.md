**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-13 |
| Titulo | Edicao de registro pelo autor e por nao autor |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T27 — Tentar editar registro de outro membro |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F31 — Edicao por nao-autor |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Autor do registro | Edicao realizada com sucesso |
| Classe 2 | Invalida | Membro nao autor | HTTP 403 retornado |
| Classe 3 | Invalida | Administrador | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Autor | Edicao realizada | Edicao realizada | P |
| 2 | Outro membro | HTTP 403 | HTTP 403 retornado | P |
| 3 | Administrador | HTTP 403 | HTTP 403 retornado | P |