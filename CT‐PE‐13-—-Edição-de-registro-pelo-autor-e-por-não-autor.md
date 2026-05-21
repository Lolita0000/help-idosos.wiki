**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-13 |
| Título | Edição de registro pelo autor e por não autor |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T27 — Tentar editar registro de outro membro |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F31 — Edição por não-autor |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Partições de Equivalência

| Classe | Tipo | Usuário | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Válida — usuário é o autor do registro que está tentando editar | Autor do registro | Edição realizada com sucesso |
| Classe 2 | Inválida — usuário é membro do workspace mas não é o autor do registro | Membro não autor | HTTP 403 retornado |
| Classe 3 | Inválida — usuário é administrador do workspace mas não é o autor do registro | Administrador | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Autor | Edição realizada | Edição realizada | P |
| 2 | Outro membro | HTTP 403 | HTTP 403 retornado | P |
| 3 | Administrador | HTTP 403 | HTTP 403 retornado | P |