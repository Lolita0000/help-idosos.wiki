**Responsável:** Pedro Antonio Aires Coelho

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
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema autentica corretamente usuarios com credenciais validas e rejeita credenciais invalidas.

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
| 1 | ana@email.com | Senha@2026 | Redirecionamento para tela inicial | A verificar | P |
| 2 | ana@email.com | senhaErrada | Mensagem: E-mail ou senha incorretos | A verificar | P |
| 3 | naoexiste@email.com | Senha@2026 | Mensagem: E-mail ou senha incorretos | A verificar | P |
| 4 | (em branco) | (em branco) | Campos destacados em vermelho | A verificar | P |