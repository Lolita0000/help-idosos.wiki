# Casos de Teste — Gabriel Eduardo Barbosa da Silva

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-03 — Registro de entrada com categoria valida e invalida

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-03 |
| Titulo | Registro de entrada com categoria valida e invalida |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T19 — Registro com categoria selecionada |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F7 — Categoria de entrada invalida |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema aceita apenas categorias validas predefinidas e rejeita valores fora do conjunto permitido.

### Particoes de Equivalencia

| Classe | Tipo | Categoria | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | Medicacao | Entrada salva com categoria Medicacao |
| Classe 2 | Valida | Consulta | Entrada salva com categoria Consulta |
| Classe 3 | Invalida | CategoriaInvalida | Sistema rejeita e retorna HTTP 400 |
| Classe 4 | Invalida | (em branco) | Campo obrigatorio destacado |

### Casos de Teste

| Caso | Categoria | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | Medicacao | Entrada salva corretamente | Entrada salva e exibida | A |
| 2 | Consulta | Entrada salva corretamente | Entrada salva e exibida | A |
| 3 | CategoriaInvalida | HTTP 400 retornado | HTTP 400 retornado | A |
| 4 | (em branco) | Mensagem de campo obrigatorio | Mensagem exibida | A |

---

## CT-PE-04 — Filtragem do historico por categoria

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-04 |
| Titulo | Filtragem do historico por categoria |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T38 — Filtrar historico por categoria |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F9 — Filtro por categoria incorreto |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | I — Implementado |

### Objetivo

Verificar se o filtro por categoria exibe apenas os registros correspondentes.

### Particoes de Equivalencia

| Classe | Tipo | Filtro | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Valida | Medicacao | Exibe apenas registros de Medicacao |
| Classe 2 | Valida | Consulta | Exibe apenas registros de Consulta |
| Classe 3 | Valida | Sem filtro | Exibe todos os registros ativos |
| Classe 4 | Valida | Categoria sem registros | Exibe mensagem de ausencia de dados |

### Casos de Teste

| Caso | Filtro | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Medicacao | Apenas registros de Medicacao | Exibido corretamente | A |
| 2 | Consulta | Apenas registros de Consulta | Exibido corretamente | A |
| 3 | Sem filtro | Todos os registros | Todos exibidos | A |
| 4 | Humor (sem registros) | Mensagem de ausencia | Mensagem exibida | A |

---

## CT-AVB-03 — Tamanho do campo descricao da entrada

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-03 |
| Titulo | Tamanho do campo descricao da entrada |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T16 — Registrar entrada com sucesso |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F40 — Entrada com campos em branco |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento do sistema nos limites de tamanho do campo descricao.

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do minimo | 0 caracteres (em branco) | Sistema rejeita |
| Minimo valido | 1 caractere | Sistema aceita |
| Maximo valido | 2000 caracteres | Sistema aceita |
| Acima do maximo | 2001 caracteres | Sistema rejeita |

### Casos de Teste

| Caso | Descricao | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-----------|-------------------|------------------|--------|
| 1 | Em branco | 0 | Campo obrigatorio | A verificar | C |
| 2 | Um caractere | 1 | Entrada aceita | A verificar | C |
| 3 | Texto longo | 2000 | Entrada aceita | A verificar | C |
| 4 | Texto muito longo | 2001 | Entrada rejeitada | A verificar | C |

---

## CT-AVB-04 — Limite de registros exibidos no historico

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-04 |
| Titulo | Limite de registros exibidos no historico |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T36 — Visualizar historico com registros |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F8 — Historico exibe registros deletados |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento da paginacao do historico nos limites de quantidade de registros.

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Historico vazio | 0 registros | Mensagem de ausencia exibida |
| Minimo com registro | 1 registro | Registro exibido sem paginacao |
| Limite da pagina | 20 registros | Todos na mesma pagina |
| Acima do limite | 21 registros | Paginacao ativada |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Mensagem de historico vazio | A verificar | C |
| 2 | 1 | Registro exibido | A verificar | C |
| 3 | 20 | Todos na primeira pagina | A verificar | C |
| 4 | 21 | Paginacao exibida | A verificar | C |

---

## CT-TD-03 — Combinacoes de campos obrigatorios na entrada

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-03 |
| Titulo | Combinacoes de campos obrigatorios na entrada do diario |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T17 — Registrar entrada sem campos obrigatorios |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F40 — Entrada com campos em branco |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Titulo preenchido | Sim | Nao | Sim | Nao |
| Descricao preenchida | Sim | Sim | Nao | Nao |
| Categoria selecionada | Sim | Sim | Sim | Nao |
| Entrada salva | Sim | Nao | Nao | Nao |
| Mensagem de erro | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Entrada salva com sucesso | A verificar | P |
| Regra 2 | Titulo em branco | Erro no campo titulo | A verificar | P |
| Regra 3 | Descricao em branco | Erro no campo descricao | A verificar | P |
| Regra 4 | Todos em branco | Erros em todos os campos | A verificar | P |

---

## CT-TD-04 — Permissoes de edicao por tipo de usuario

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
