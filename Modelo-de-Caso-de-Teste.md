# Casos de Teste — Jair Ramos Santos

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-11 — Criacao de workspace com dados validos e invalidos

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-11 |
| Titulo | Criacao de workspace com dados validos e invalidos |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T1 — Criar workspace com dados validos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Dados | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Nome e sujeito preenchidos | Workspace criado com sucesso |
| Classe 2 | Invalida | Nome preenchido sem sujeito | Sistema bloqueia e destaca campo |
| Classe 3 | Invalida | Sujeito preenchido sem nome | Sistema bloqueia e destaca campo |
| Classe 4 | Invalida | Todos os campos vazios | Todos os campos destacados |

### Casos de Teste

| Caso | Nome | Sujeito | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | Cuidados Sr Joao | Sr Joao | Workspace criado | Workspace criado | A |
| 2 | Cuidados Sr Joao | (vazio) | Campo sujeito destacado | Campo destacado | A |
| 3 | (vazio) | Sr Joao | Campo nome destacado | Campo destacado | A |
| 4 | (vazio) | (vazio) | Ambos os campos destacados | Campos destacados | A |

---

## CT-PE-12 — Exclusao logica e fisica de registros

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
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Exclusao pelo autor | Status deleted no banco e sumo do historico |
| Classe 2 | Valida | Exclusao pelo admin | Status deleted no banco e registro no AuditLog |
| Classe 3 | Invalida | Exclusao fisica detectada | Registro removido fisicamente — falha |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| 1 | Autor exclui | Status deleted no banco | Status correto no banco | A |
| 2 | Admin exclui | Status deleted e AuditLog | Ambos corretos | A |
| 3 | Verificacao banco | Sem remocao fisica | Nenhum DELETE fisico encontrado | A |

---

## CT-AVB-11 — Tamanho do nome do workspace

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-11 |
| Titulo | Tamanho do nome do workspace |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T1 — Criar workspace com dados validos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do minimo | 0 caracteres | Campo obrigatorio |
| Minimo valido | 1 caractere | Workspace aceito |
| Maximo valido | 100 caracteres | Workspace aceito |
| Acima do maximo | 101 caracteres | Nome rejeitado |

### Casos de Teste

| Caso | Nome | Tamanho | Resultado Esperado | Estado |
|------|------|---------|-------------------|--------|
| 1 | (vazio) | 0 | Campo obrigatorio | C |
| 2 | A | 1 | Workspace criado | C |
| 3 | Nome com 100 chars | 100 | Workspace criado | C |
| 4 | Nome com 101 chars | 101 | Nome rejeitado | C |

---

## CT-AVB-12 — Prazo de validade do link de redefinicao de senha

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-12 |
| Titulo | Prazo de validade do link de redefinicao de senha |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF30 — Link de redefinicao de senha |
| Requisito | R10 — HU-10 Redefinir senha de membro |
| Modo de Falha | F30 — Link de redefinicao reutilizado |
| Responsavel | Jair Ramos Santos |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiracao | 59 minutos apos geracao | Link valido |
| No limite | 60 minutos exatos | Link invalido |
| Apos expiracao | 61 minutos | Link invalido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Estado |
|------|-------|--------------------|--------|
| 1 | 59 min | Link aceito | C |
| 2 | 60 min | Link expirado | C |
| 3 | 61 min | Link expirado | C |

---

## CT-TD-11 — Combinacoes de campos na criacao de workspace

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-11 |
| Titulo | Combinacoes de campos na criacao de workspace |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T2 — Criar workspace sem sujeito |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Nome do workspace preenchido | Sim | Sim | Nao | Nao |
| Nome do sujeito preenchido | Sim | Nao | Sim | Nao |
| Workspace criado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Todos os campos preenchidos | Workspace criado | P |
| Regra 2 | Sem sujeito | Erro no campo sujeito | P |
| Regra 3 | Sem nome | Erro no campo nome | P |
| Regra 4 | Todos vazios | Erros em todos os campos | P |

---

## CT-TD-12 — Combinacoes de papel na exclusao de conta LGPD

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-12 |
| Titulo | Combinacoes de papel na exclusao de conta LGPD |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T23 — Exclusao bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusao de dados LGPD |
| Modo de Falha | F29 — Admin sem transferencia |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario e administrador | Nao | Sim | Sim |
| Workspace tem membros ativos | Nao | Sim | Nao |
| Exclusao realizada | Sim | Nao | Sim |
| Aviso de transferencia exibido | Nao | Sim | Nao |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Membro comum solicita exclusao | Conta excluida | P |
| Regra 2 | Admin com membros solicita exclusao | Aviso e bloqueio | P |
| Regra 3 | Admin sem membros solicita exclusao | Conta excluida | P |

---

# Casos de Teste — Derick Rangel Cordeiro de Oliveira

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

# Casos de Teste — Maria Sabrina Pinho dos Santos

---

## CT-PE-17 — Geracao de PDF com usuario autorizado e nao autorizado

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-17 |
| Titulo | Geracao de PDF com usuario autorizado e nao autorizado |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF11 — PDF com dados do workspace correto |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F11 — PDF com dados de workspace errado |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Membro do workspace | PDF gerado com dados corretos |
| Classe 2 | Invalida | Nao membro | HTTP 403 retornado |
| Classe 3 | Invalida | Membro de outro workspace | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | PDF gerado | PDF gerado corretamente | A |
| 2 | Nao membro | HTTP 403 | HTTP 403 retornado | A |
| 3 | Membro de outro workspace | HTTP 403 | HTTP 403 retornado | A |

---

## CT-PE-18 — PDF com registros ativos e registros deletados

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-18 |
| Titulo | PDF com registros ativos e registros deletados |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T45 — PDF nao inclui registros excluidos |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F42 — PDF com registros deletados |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | I — Implementado |

### Particoes de Equivalencia

| Classe | Tipo | Registros | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | Apenas registros ativos | PDF com todos os registros ativos |
| Classe 2 | Valida | Mix de ativos e deletados | PDF apenas com ativos |
| Classe 3 | Invalida | Apenas registros deletados | PDF nao gerado ou vazio |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Apenas ativos | PDF com todos os ativos | Correto | A |
| 2 | Mix de ativos e deletados | PDF apenas com ativos | Deletados excluidos | A |
| 3 | Apenas deletados | Mensagem de ausencia | Mensagem exibida | A |

---

## CT-AVB-17 — Limite de registros no relatorio PDF

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-17 |
| Titulo | Limite de registros no relatorio PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T41 — Gerar PDF com registros disponiveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Registros | Resultado Esperado |
|--------|-----------|-------------------|
| Minimo | 0 registros | Mensagem de ausencia |
| Minimo com conteudo | 1 registro | PDF gerado |
| Volume normal | 100 registros | PDF gerado sem degradacao |
| Volume alto | 1000 registros | PDF gerado com tempo aceitavel |

### Casos de Teste

| Caso | Registros | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| 1 | 0 | Mensagem de ausencia | C |
| 2 | 1 | PDF gerado | C |
| 3 | 100 | PDF gerado normalmente | C |
| 4 | 1000 | PDF gerado em tempo aceitavel | C |

---

## CT-AVB-18 — Tempo maximo de geracao do PDF

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-18 |
| Titulo | Tempo maximo de geracao do PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF12 — Geracao assincrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | C — Em construcao |

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 9 segundos | PDF disponibilizado no prazo |
| No limite | 10 segundos | PDF disponibilizado no limite |
| Acima do limite | 11 segundos | Timeout exibido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Estado |
|------|-------|--------------------|--------|
| 1 | 9s | PDF disponibilizado | C |
| 2 | 10s | PDF no limite | C |
| 3 | 11s | Timeout exibido | C |

---

## CT-TD-17 — Combinacoes de acesso de membro removido

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-17 |
| Titulo | Combinacoes de acesso de membro removido |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF41 — Acesso de membro removido |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F41 — Membro removido acessa workspace |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuario autenticado | Sim | Sim | Sim |
| Usuario e membro ativo | Sim | Nao | Nao |
| Token ainda valido | Sim | Sim | Nao |
| Acesso permitido | Sim | Nao | Nao |
| HTTP 403 retornado | Nao | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Estado |
|------|-----------|-------------------|--------|
| Regra 1 | Membro ativo com token valido | Acesso concedido | P |
| Regra 2 | Membro removido com token ainda valido | HTTP 403 | P |
| Regra 3 | Membro removido com token expirado | HTTP 401 | P |

---

## CT-TD-18 — Combinacoes de carga e desempenho do sistema

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-18 |
| Titulo | Combinacoes de carga e desempenho do sistema |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF43 — Carga com 1000 usuarios simultaneos |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F43 — Escalabilidade insuficiente |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuarios simultaneos ate 100 | Sim | Nao | Nao |
| Usuarios simultaneos ate 1000 | Nao | Sim | Nao |
| Usuarios simultaneos acima de 1000 | Nao | Nao | Sim |
| Tempo de resposta dentro do limite | Sim | Sim | Nao |
| Degradacao de desempenho | Nao | Nao | Sim |

### Casos de Teste

| Caso | Usuarios | Resultado Esperado | Estado |
|------|----------|-------------------|--------|
| Regra 1 | Ate 100 | Tempo dentro do limite | P |
| Regra 2 | Ate 1000 | Tempo dentro do limite | P |
| Regra 3 | Acima de 1000 | Degradacao identificada | P |
