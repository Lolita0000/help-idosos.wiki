**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-01 |
| Título | Login com credenciais válidas e inválidas |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T7 — Login com credenciais válidas |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F1 — Token JWT não validado |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema autentica corretamente usuários com credenciais válidas e rejeita credenciais inválidas.

### Partições de Equivalência

| Classe | Tipo | E-mail | Senha | Resultado Esperado |
|--------|------|--------|-------|-------------------|
| Classe 1 | Válida — e-mail cadastrado e senha corresponde ao cadastro | ana@email.com | Senha@2026 | Login realizado e redirecionamento para tela inicial |
| Classe 2 | Inválida — senha diferente da cadastrada para o e-mail informado | ana@email.com | senhaErrada | Mensagem de erro e acesso negado |
| Classe 3 | Inválida — e-mail não existe na base de dados do sistema | naoexiste@email.com | Senha@2026 | Mensagem de erro e acesso negado |
| Classe 4 | Inválida — campos obrigatórios não preenchidos | (em branco) | (em branco) | Campos destacados e mensagem de obrigatoriedade |

### Casos de Teste

| Caso | E-mail | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|-------|--------------------|------------------|--------|
| 1 | ana@email.com | Senha@2026 | Redirecionamento para tela inicial | A verificar | P |
| 2 | ana@email.com | senhaErrada | Mensagem: E-mail ou senha incorretos | A verificar | P |
| 3 | naoexiste@email.com | Senha@2026 | Mensagem: E-mail ou senha incorretos | A verificar | P |
| 4 | (em branco) | (em branco) | Campos destacados em vermelho | A verificar | P |