# Casos de Teste — Leticia Rodrigues de Souza

---

## CT-PE-15 — Visualizacao do historico com e sem registros

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-15 |
| Titulo | Visualizacao do historico com e sem registros |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T36 — Visualizar historico com registros |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F8 — Historico exibe registros deletados |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Workspace com registros ativos | Lista de registros exibida |
| Classe 2 | Valida | Workspace sem registros | Mensagem de historico vazio |
| Classe 3 | Invalida | Registro com status deleted | Nao aparece no historico |
| Classe 4 | Invalida | Usuario nao membro | HTTP 403 retornado |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Com registros ativos | Lista exibida | Lista exibida | A |
| 2 | Sem registros | Mensagem de vazio | Mensagem exibida | A |
| 3 | Registros deletados | Nao aparecem | Nao exibidos | A |
| 4 | Nao membro | HTTP 403 | HTTP 403 retornado | A |

---

## CT-PE-16 — Ingresso com convite valido expirado e invalido

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-16 |
| Titulo | Ingresso com convite valido expirado e invalido |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Codigo | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Valida | Codigo valido e dentro do prazo | Ingresso realizado |
| Classe 2 | Invalida | Codigo expirado (mais de 24h) | Mensagem de expiracao |
| Classe 3 | Invalida | Codigo inexistente | Mensagem de codigo invalido |

### Casos de Teste

| Caso | Codigo | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Valido dentro do prazo | Ingresso realizado | Ingresso realizado | A |
| 2 | Expirado | Mensagem de expiracao | Mensagem exibida | A |
| 3 | Inexistente | Mensagem de invalido | Mensagem exibida | A |

---

## CT-AVB-15 — Limite de tentativas antes do bloqueio por forca bruta

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-15 |
| Titulo | Limite de tentativas antes do bloqueio por forca bruta |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF36 — Bloqueio por forca bruta |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F36 — Sem bloqueio por forca bruta |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Tentativas | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do limite | 4 tentativas erradas | Conta nao bloqueada |
| No limite | 5 tentativas erradas | Conta bloqueada por 15 min |
| Acima do limite | 6 tentativas erradas | Conta ja bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| 1 | 4 erradas | Nao bloqueada | C |
| 2 | 5 erradas | Bloqueada por 15 min | C |
| 3 | 6 erradas | Ja bloqueada | C |

---

## CT-AVB-16 — Tamanho do codigo de convite

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-16 |
| Titulo | Tamanho e formato do codigo de convite |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T13 — Ingressar com convite invalido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do formato | 7 caracteres | Codigo rejeitado |
| Formato correto | 8 caracteres (ELC-XXXX) | Codigo aceito se valido |
| Acima do formato | 9 caracteres | Codigo rejeitado |

### Casos de Teste

| Caso | Codigo | Resultado Esperado | Estado |
|------|--------|--------------------|--------|
| 1 | ELC-123 (7 chars) | Codigo rejeitado | C |
| 2 | ELC-1234 (8 chars) | Verificado no banco | C |
| 3 | ELC-12345 (9 chars) | Codigo rejeitado | C |

---

## CT-TD-15 — Combinacoes de filtros no historico

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-15 |
| Titulo | Combinacoes de filtros no historico |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T38 — Filtrar historico por categoria |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F9 — Filtro por categoria incorreto |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Filtro por categoria aplicado | Sim | Nao | Sim | Nao |
| Filtro por autor aplicado | Nao | Sim | Sim | Nao |
| Registros encontrados | Sim | Sim | Sim | Sim |
| Lista filtrada exibida | Sim | Sim | Sim | Nao |
| Todos os registros exibidos | Nao | Nao | Nao | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Filtro por categoria apenas | Apenas registros da categoria | P |
| Regra 2 | Filtro por autor apenas | Apenas registros do autor | P |
| Regra 3 | Filtro por categoria e autor | Registros de ambos | P |
| Regra 4 | Sem filtros | Todos os registros ativos | P |

---

## CT-TD-16 — Combinacoes de estado do convite e resultado

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-16 |
| Titulo | Combinacoes de estado do convite e resultado de ingresso |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF39 — Codigo de convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Codigo existe no banco | Sim | Sim | Nao | Nao |
| Codigo dentro do prazo | Sim | Nao | Sim | Nao |
| Ingresso realizado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Codigo valido e no prazo | Ingresso realizado | P |
| Regra 2 | Codigo valido mas expirado | Mensagem de expiracao | P |
| Regra 3 | Codigo inexistente | Mensagem de invalido | P |
| Regra 4 | Campo em branco | Campo obrigatorio | P |

---