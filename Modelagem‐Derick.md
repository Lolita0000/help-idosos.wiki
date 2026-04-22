# Casos de Teste — Derick Rangel Cordeiro de Oliveira

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-13 — Edicao de registro pelo autor e por nao autor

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
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Autor do registro | Edicao realizada com sucesso |
| Classe 2 | Invalida | Membro nao autor | HTTP 403 retornado |
| Classe 3 | Invalida | Administrador | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Autor | Edicao realizada | Edicao realizada | A |
| 2 | Outro membro | HTTP 403 | HTTP 403 retornado | A |
| 3 | Administrador | HTTP 403 | HTTP 403 retornado | A |

---

## CT-PE-14 — Exclusao de registro por autor admin e membro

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
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Autor do registro | Registro marcado como deleted |
| Classe 2 | Valida | Administrador | Registro marcado como deleted e auditado |
| Classe 3 | Invalida | Membro comum nao autor | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Autor | Registro excluido logicamente | Excluido com status deleted | A |
| 2 | Admin | Excluido e auditado | Excluido e AuditLog gerado | A |
| 3 | Membro comum | HTTP 403 | HTTP 403 retornado | A |

---

## CT-AVB-13 — Tamanho maximo do conteudo editado

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-13 |
| Titulo | Tamanho maximo do conteudo editado |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T26 — Editar registro como autor |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F32 — Edicao sem indicacao visual |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Caracteres | Resultado Esperado |
|--------|-----------|-------------------|
| Minimo valido | 1 | Edicao aceita |
| Maximo valido | 2000 | Edicao aceita |
| Acima do maximo | 2001 | Edicao rejeitada |
| Em branco | 0 | Campo obrigatorio |

### Casos de Teste

| Caso | Caracteres | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| 1 | 0 | Campo obrigatorio | C |
| 2 | 1 | Edicao aceita | C |
| 3 | 2000 | Edicao aceita | C |
| 4 | 2001 | Edicao rejeitada | C |

---

## CT-AVB-14 — Tempo de registro do timestamp no servidor

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-14 |
| Titulo | Verificacao do timestamp gerado pelo servidor |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF35 — Timestamp gerado pelo servidor |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F35 — Timestamp manipulado pelo cliente |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Diferenca | Resultado Esperado |
|--------|-----------|-------------------|
| Timestamp do cliente igual ao servidor | 0 segundos de diferenca | Coincidencia aceita |
| Timestamp manipulado para futuro | +1 ano | Sistema usa timestamp do servidor |
| Timestamp manipulado para passado | -1 ano | Sistema usa timestamp do servidor |

### Casos de Teste

| Caso | Timestamp enviado | Resultado Esperado | Estado |
|------|------------------|-------------------|--------|
| 1 | Atual correto | Timestamp do servidor usado | C |
| 2 | Data futura (+1 ano) | Ignorado e substituido pelo servidor | C |
| 3 | Data passada (-1 ano) | Ignorado e substituido pelo servidor | C |

---

## CT-TD-13 — Combinacoes de autor e permissao de edicao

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

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Autor edita proprio registro | Edicao realizada e auditada | P |
| Regra 2 | Admin tenta editar registro alheio | HTTP 403 | P |
| Regra 3 | Membro comum edita registro alheio | HTTP 403 | P |

---

## CT-TD-14 — Combinacoes de papel e permissao de exclusao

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

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Autor exclui proprio registro | Exclusao realizada e auditada | P |
| Regra 2 | Admin exclui qualquer registro | Exclusao realizada e auditada | P |
| Regra 3 | Membro comum exclui registro alheio | HTTP 403 | P |

---