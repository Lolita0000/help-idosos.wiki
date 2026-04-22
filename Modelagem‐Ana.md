# Casos de Teste — Ana Luiza Rodrigues Machado

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-07 — Tempo de resposta dentro e fora do limite

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-07 |
| Titulo | Tempo de resposta dentro e fora do limite de 150ms |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF16 — Desempenho das operacoes principais |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F16 — Desempenho acima de 150ms |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema responde dentro do limite de 150ms para as operacoes principais.

### Particoes de Equivalencia

| Classe | Tipo | Tempo | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Ate 150ms | Operacao dentro do limite aceitavel |
| Classe 2 | Invalida | Entre 151ms e 500ms | Operacao fora do limite aceitavel |
| Classe 3 | Invalida | Acima de 500ms | Timeout ou degradacao critica |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 100ms | Dentro do limite | Dentro do limite | A |
| 2 | 200ms | Fora do limite | Fora do limite identificado | A |
| 3 | 600ms | Degradacao critica | Degradacao identificada | A |

---

## CT-PE-08 — Interface em diferentes resolucoes de tela

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-08 |
| Titulo | Interface em diferentes resolucoes de tela |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF18 — Responsividade em dispositivos moveis |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F18 — Interface nao responsiva |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | I — Implementado |

### Objetivo

Verificar se a interface do sistema se adapta corretamente a diferentes resolucoes de tela.

### Particoes de Equivalencia

| Classe | Tipo | Resolucao | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | 1920x1080 (desktop) | Interface correta |
| Classe 2 | Valida | 768x1024 (tablet) | Interface responsiva |
| Classe 3 | Valida | 360x640 (mobile) | Interface responsiva |
| Classe 4 | Invalida | Abaixo de 320px | Interface pode ter problemas |

### Casos de Teste

| Caso | Resolucao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 1920x1080 | Interface correta | Interface correta | A |
| 2 | 768x1024 | Interface responsiva | Interface responsiva | A |
| 3 | 360x640 | Interface responsiva | Interface responsiva | A |
| 4 | 280x600 | Problemas de layout | A verificar | I |

---

## CT-AVB-07 — Limite de 150ms no tempo de resposta

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-07 |
| Titulo | Limite de 150ms no tempo de resposta |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF16 — Desempenho das operacoes principais |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F16 — Desempenho acima de 150ms |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento do sistema exatamente no limite de 150ms de tempo de resposta.

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 149ms | Dentro do aceitavel |
| No limite | 150ms | No limite aceitavel |
| Acima do limite | 151ms | Fora do limite aceitavel |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 149ms | Aceitavel | A verificar | C |
| 2 | 150ms | No limite | A verificar | C |
| 3 | 151ms | Fora do limite | A verificar | C |

---

## CT-AVB-08 — Resolucoes de tela nos limites de responsividade

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-08 |
| Titulo | Resolucoes de tela nos limites de responsividade |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF18 — Responsividade em dispositivos moveis |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F18 — Interface nao responsiva |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento da interface nos limites minimos de resolucao de tela suportados.

### Valores de Borda

| Limite | Resolucao | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do minimo | 319px | Interface com problemas |
| Minimo valido | 320px | Interface funcionando |
| Resolucao padrao mobile | 360px | Interface correta |

### Casos de Teste

| Caso | Resolucao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 319px | Problemas de layout | A verificar | C |
| 2 | 320px | Interface funcionando | A verificar | C |
| 3 | 360px | Interface correta | A verificar | C |

---

## CT-TD-07 — Compatibilidade por navegador e funcionalidade

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-07 |
| Titulo | Compatibilidade por navegador e funcionalidade |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF17 — Compatibilidade entre navegadores |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F17 — Incompatibilidade com Firefox ou Edge |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo

Verificar se todas as funcionalidades principais operam corretamente nos tres navegadores suportados.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Navegador Chrome | Sim | Nao | Nao |
| Navegador Firefox | Nao | Sim | Nao |
| Navegador Edge | Nao | Nao | Sim |
| Funcionalidades operando | Sim | Sim | Sim |
| Erros encontrados | Nao | A verificar | A verificar |

### Casos de Teste

| Caso | Navegador | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Chrome | Todas funcionalidades ok | A verificar | P |
| Regra 2 | Firefox | Todas funcionalidades ok | A verificar | P |
| Regra 3 | Edge | Todas funcionalidades ok | A verificar | P |

---

## CT-TD-08 — Mensagens de erro por tipo de falha

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-08 |
| Titulo | Mensagens de erro por tipo de falha |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF19 — Mensagens de erro ao usuario |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F19 — Mensagens de erro genericas |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo

Verificar se o sistema exibe mensagens de erro especificas e orientativas para cada tipo de falha.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Campo obrigatorio vazio | Sim | Nao | Nao | Nao |
| Valor fora do formato | Nao | Sim | Nao | Nao |
| Erro de autorizacao | Nao | Nao | Sim | Nao |
| Erro de servidor | Nao | Nao | Nao | Sim |
| Mensagem especifica exibida | Sim | Sim | Sim | Sim |

### Casos de Teste

| Caso | Tipo de Erro | Resultado Esperado | Resultado Obtido | Estado |
|------|-------------|-------------------|------------------|--------|
| Regra 1 | Campo obrigatorio vazio | Mensagem indicando campo | A verificar | P |
| Regra 2 | Formato invalido | Mensagem de formato incorreto | A verificar | P |
| Regra 3 | Sem autorizacao | Mensagem de acesso negado | A verificar | P |
| Regra 4 | Erro de servidor | Mensagem de erro interno | A verificar | P |
