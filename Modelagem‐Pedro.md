# Casos de Teste — Pedro Antonio Aires Coelho

**Projeto:** Elo de Cuidado | **Grupo:** 10 — UCB 2026

---

## CT-PE-01 — Login com credenciais validas e invalidas

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-01 |
| Titulo | Login com credenciais validas e invalidas |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T7 — Login com credenciais validas |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F1 — Token JWT nao validado |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema autentica corretamente usuarios com credenciais validas e rejeita credenciais invalidas.

### Preconditions

- Usuario cadastrado com e-mail ana@email.com e senha Senha@2026
- Sistema disponivel e acessivel

### Particoes de Equivalencia

| Classe | Tipo | E-mail | Senha | Resultado Esperado |
|--------|------|--------|-------|-------------------|
| Classe 1 | Valida | ana@email.com | Senha@2026 | Login realizado e redirecionamento para tela inicial |
| Classe 2 | Invalida | ana@email.com | senhaErrada | Mensagem de erro e acesso negado |
| Classe 3 | Invalida | naoexiste@email.com | Senha@2026 | Mensagem de erro e acesso negado |
| Classe 4 | Invalida | (em branco) | (em branco) | Campos destacados e mensagem de obrigatoriedade |

### Casos de Teste

| Caso | E-mail | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|-------|--------------------|------------------|--------|
| 1 | ana@email.com | Senha@2026 | Redirecionamento para tela inicial | Redirecionamento realizado | A |
| 2 | ana@email.com | senhaErrada | Mensagem: E-mail ou senha incorretos | Mensagem exibida corretamente | A |
| 3 | naoexiste@email.com | Senha@2026 | Mensagem: E-mail ou senha incorretos | Mensagem exibida corretamente | A |
| 4 | (em branco) | (em branco) | Campos destacados em vermelho | Campos destacados corretamente | A |

---

## CT-PE-02 — Cadastro com senha fraca e senha forte

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-02 |
| Titulo | Cadastro com senha fraca e senha forte |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF3 — Senha fraca no cadastro |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F3 — Senha fraca aceita |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | I — Implementado |

### Objetivo

Verificar se o sistema rejeita senhas fracas e aceita apenas senhas que atendam aos criterios minimos de seguranca.

### Preconditions

- Tela de cadastro acessivel
- Sistema disponivel

### Particoes de Equivalencia

| Classe | Tipo | Senha | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Senha@2026 | Cadastro realizado com sucesso |
| Classe 2 | Invalida | 123456 | Sistema rejeita e exibe mensagem de senha fraca |
| Classe 3 | Invalida | abc | Sistema rejeita por tamanho insuficiente |
| Classe 4 | Invalida | (em branco) | Campo destacado como obrigatorio |

### Casos de Teste

| Caso | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | Senha@2026 | Cadastro realizado | Cadastro realizado com sucesso | A |
| 2 | 123456 | Senha rejeitada | Senha rejeitada com mensagem | A |
| 3 | abc | Senha rejeitada | Senha rejeitada com mensagem | A |
| 4 | (em branco) | Campo obrigatorio | Campo destacado corretamente | A |

---

## CT-AVB-01 — Tamanho minimo e maximo da senha

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-01 |
| Titulo | Tamanho minimo e maximo da senha |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF3 — Senha fraca no cadastro |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F3 — Senha fraca aceita |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | C — Em construcao |

### Objetivo

Verificar o comportamento do sistema nos limites de tamanho de senha aceitos.

### Preconditions

- Tela de cadastro acessivel
- Minimo definido: 8 caracteres

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do minimo | 7 caracteres | Sistema rejeita a senha |
| Minimo valido | 8 caracteres | Sistema aceita a senha |
| Acima do minimo | 9 caracteres | Sistema aceita a senha |

### Casos de Teste

| Caso | Senha | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|---------|-------------------|------------------|--------|
| 1 | Senh@20 | 7 | Senha rejeitada | A verificar | C |
| 2 | Senh@202 | 8 | Senha aceita | A verificar | C |
| 3 | Senh@2026 | 9 | Senha aceita | A verificar | C |

---

## CT-AVB-02 — Tentativas de login antes do bloqueio

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-02 |
| Titulo | Tentativas de login antes do bloqueio |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF4 — Token apos logout |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F36 — Sem bloqueio por forca bruta |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | C — Em construcao |

### Objetivo

Verificar se o sistema bloqueia a conta apos exatamente 5 tentativas incorretas de login.

### Preconditions

- Usuario cadastrado no sistema
- Sistema disponivel

### Valores de Borda

| Limite | Tentativas | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do limite | 4 tentativas erradas | Sistema nao bloqueia |
| No limite | 5 tentativas erradas | Sistema bloqueia a conta |
| Acima do limite | 6 tentativas erradas | Conta ja bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 4 erradas | Conta nao bloqueada | A verificar | C |
| 2 | 5 erradas | Conta bloqueada por 15 min | A verificar | C |
| 3 | 6 erradas | Mensagem de conta bloqueada | A verificar | C |

---

## CT-TD-01 — Combinacoes de e-mail e senha no login

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-01 |
| Titulo | Combinacoes de e-mail e senha no login |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T7 — Login com credenciais validas |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F1 — Token JWT nao validado |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | P — Pendente |

### Objetivo

Verificar todas as combinacoes possiveis de e-mail e senha no processo de login.

### Preconditions

- Usuario cadastrado com e-mail valido e senha valida
- Sistema disponivel

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| E-mail valido e cadastrado | Sim | Sim | Nao | Nao |
| Senha correta | Sim | Nao | Sim | Nao |
| Login realizado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |
| Campos destacados | Nao | Nao | Nao | Sim |

### Casos de Teste

| Caso | E-mail | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|-------|--------------------|------------------|--------|
| Regra 1 | Valido e cadastrado | Correta | Login realizado | A verificar | P |
| Regra 2 | Valido e cadastrado | Incorreta | Mensagem de erro | A verificar | P |
| Regra 3 | Nao cadastrado | Qualquer | Mensagem de erro | A verificar | P |
| Regra 4 | Em branco | Em branco | Campos destacados | A verificar | P |

---

## CT-TD-02 — Combinacoes de campos no cadastro

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-02 |
| Titulo | Combinacoes de campos no cadastro |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T6 — Cadastrar usuario com dados validos |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F2 — Cadastro com e-mail duplicado |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | P — Pendente |

### Objetivo

Verificar o comportamento do sistema para todas as combinacoes de preenchimento dos campos de cadastro.

### Preconditions

- Tela de cadastro acessivel
- Sistema disponivel

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 | Regra 5 |
|----------|---------|---------|---------|---------|---------|
| Nome preenchido | Sim | Sim | Sim | Sim | Nao |
| E-mail valido e unico | Sim | Sim | Nao | Sim | Sim |
| Senha forte | Sim | Nao | Sim | Sim | Sim |
| Confirmacao igual a senha | Sim | Sim | Sim | Nao | Sim |
| Cadastro realizado | Sim | Nao | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos validos | Cadastro realizado | A verificar | P |
| Regra 2 | Senha fraca | Erro de senha insuficiente | A verificar | P |
| Regra 3 | E-mail duplicado | Erro de e-mail ja cadastrado | A verificar | P |
| Regra 4 | Confirmacao diferente | Erro de senhas diferentes | A verificar | P |
| Regra 5 | Nome em branco | Campo obrigatorio destacado | A verificar | P |
