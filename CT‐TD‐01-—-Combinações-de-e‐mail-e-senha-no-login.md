**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-01 |
| Título | Combinações de e-mail e senha no login |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T7 - Login com credenciais válidas |
| Requisito | R2 - HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F1 - Token JWT não validado |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P - Pendente |

### Objetivo
Verificar todas as combinações possíveis de e-mail e senha no processo de login.

### Condição Inicial
Usuário na tela de login com os campos de e-mail e senha em branco. A conta "ana.ferreira@email.com" com senha "Senha@2026" já está cadastrada no sistema.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| E-mail | "ana.ferreira@email.com" | "ana.ferreira@email.com" | "naoexiste@email.com" | (em branco) |
| Senha | "Senha@2026" | "senhaErrada123" | "Senha@2026" | (em branco) |
| Login realizado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim | Sim | Não |
| Campos destacados | Não | Não | Não | Sim |

### Casos de Teste

| Caso | E-mail | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|-------|--------------------|------------------|--------|
| Regra 1 | ana.ferreira@email.com | Senha@2026 | Login realizado | A verificar | P |
| Regra 2 | ana.ferreira@email.com | senhaErrada123 | Mensagem de erro | A verificar | P |
| Regra 3 | naoexiste@email.com | Senha@2026 | Mensagem de erro | A verificar | P |
| Regra 4 | (em branco) | (em branco) | Campos destacados | A verificar | P |