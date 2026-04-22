# Casos de Teste — Anna Julia Curcio Marques

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-05 — Ingresso com codigo de convite valido e invalido

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-05 |
| Titulo | Ingresso com codigo de convite valido e invalido |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T11 — Ingressar com convite valido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Anna Julia Curcio Marques |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema aceita apenas codigos de convite validos e dentro do prazo, rejeitando codigos expirados ou inexistentes.

### Particoes de Equivalencia

| Classe | Tipo | Codigo | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Valida | Codigo valido dentro do prazo | Usuario adicionado ao workspace |
| Classe 2 | Invalida | Codigo expirado | Mensagem de codigo expirado |
| Classe 3 | Invalida | Codigo inexistente | Mensagem de codigo invalido |
| Classe 4 | Invalida | Campo em branco | Mensagem de campo obrigatorio |

### Casos de Teste

| Caso | Codigo | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | ELC-38XZ (valido) | Ingresso realizado | Ingresso realizado | A |
| 2 | Codigo expirado | Mensagem de expiracao | Mensagem exibida | A |
| 3 | ZZZ-9999 (invalido) | Mensagem de codigo invalido | Mensagem exibida | A |
| 4 | (em branco) | Campo obrigatorio | Mensagem exibida | A |

---

## CT-PE-06 — Geracao de PDF com e sem registros

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-06 |
| Titulo | Geracao de PDF com e sem registros |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T41 — Gerar PDF com registros disponiveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F13 — PDF gerado sem registros |
| Responsavel | Anna Julia Curcio Marques |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema gera o PDF corretamente quando ha registros e exibe mensagem adequada quando nao ha.

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Workspace com registros no periodo | PDF gerado e disponibilizado |
| Classe 2 | Invalida | Workspace sem registros | Mensagem de ausencia de dados |
| Classe 3 | Invalida | Periodo sem registros | Mensagem de ausencia de dados |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Com registros no periodo | PDF gerado | PDF gerado e baixado | A |
| 2 | Sem registros | Mensagem de ausencia | Mensagem exibida | A |
| 3 | Periodo sem registros | Mensagem de ausencia | Mensagem exibida | A |

---

## CT-AVB-05 — Tempo de expiracao do codigo de convite

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-05 |
| Titulo | Tempo de expiracao do codigo de convite |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF14 — Convite por nao-admin |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Anna Julia Curcio Marques |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento do sistema nos limites do prazo de validade do codigo de convite (24 horas).

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiracao | 23h59min apos geracao | Codigo aceito |
| No limite | 24h exatas apos geracao | Codigo recusado |
| Apos expiracao | 24h01min apos geracao | Codigo recusado |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 23h59min | Ingresso realizado | A verificar | C |
| 2 | 24h exatas | Codigo expirado | A verificar | C |
| 3 | 24h01min | Codigo expirado | A verificar | C |

---

## CT-AVB-06 — Tempo de geracao do relatorio PDF

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-06 |
| Titulo | Tempo de geracao do relatorio PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF12 — Geracao assincrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Anna Julia Curcio Marques |
| Estado | C — Em construcao |

### Objetivo

Verificar se o sistema gera o PDF dentro do limite de 10 segundos definido na especificacao.

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 9 segundos | PDF disponibilizado dentro do prazo |
| No limite | 10 segundos | PDF disponibilizado no limite |
| Acima do limite | 11 segundos | Timeout exibido ao usuario |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 9s | PDF disponibilizado | A verificar | C |
| 2 | 10s | PDF disponibilizado no limite | A verificar | C |
| 3 | 11s | Mensagem de timeout | A verificar | C |

---

## CT-TD-05 — Combinacoes de validade do codigo de convite

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-05 |
| Titulo | Combinacoes de validade do codigo de convite |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F14 — Convite gerado por nao-admin |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo

Verificar todas as combinacoes possiveis de estado do codigo de convite e o resultado esperado do sistema.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Codigo existe no sistema | Sim | Sim | Nao | Nao |
| Codigo dentro do prazo | Sim | Nao | Sim | Nao |
| Usuario ja e membro | Nao | Nao | Nao | Nao |
| Ingresso realizado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Codigo valido e dentro do prazo | Ingresso realizado | A verificar | P |
| Regra 2 | Codigo valido mas expirado | Mensagem de expiracao | A verificar | P |
| Regra 3 | Codigo inexistente | Mensagem de codigo invalido | A verificar | P |
| Regra 4 | Campo em branco | Mensagem de campo obrigatorio | A verificar | P |

---

## CT-TD-06 — Combinacoes de filtros na geracao de PDF

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-06 |
| Titulo | Combinacoes de filtros na geracao de PDF |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T43 — PDF disponibilizado para download |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F11 — PDF com dados de workspace errado |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo

Verificar o comportamento do sistema para todas as combinacoes de filtros e condicoes na geracao do relatorio PDF.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Periodo preenchido | Sim | Nao | Sim | Sim |
| Registros no periodo | Sim | Sim | Nao | Sim |
| Usuario membro do workspace | Sim | Sim | Sim | Nao |
| PDF gerado | Sim | Nao | Nao | Nao |
| Mensagem de erro | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os filtros validos e com registros | PDF gerado | A verificar | P |
| Regra 2 | Periodo nao preenchido | Erro de campo obrigatorio | A verificar | P |
| Regra 3 | Periodo sem registros | Mensagem de ausencia de dados | A verificar | P |
| Regra 4 | Usuario nao membro | HTTP 403 retornado | A verificar | P |
