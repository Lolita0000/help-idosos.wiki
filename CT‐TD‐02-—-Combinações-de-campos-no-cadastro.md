**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-02 |
| Título | Combinações de campos no cadastro |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T6 - Cadastrar usuário com dados válidos |
| Requisito | R2 - HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F2 - Cadastro com e-mail duplicado |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P - Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinações de preenchimento dos campos de cadastro.

### Condição Inicial
Usuário na tela de cadastro com todos os campos em branco. O e-mail "ana.ferreira@email.com" já está cadastrado no sistema.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 | Regra 5 |
|----------|---------|---------|---------|---------|---------|
| Nome | "Ana Paula Ferreira" | "Ana Paula Ferreira" | "Ana Paula Ferreira" | "Ana Paula Ferreira" | (em branco) |
| E-mail | "nova@email.com" | "nova@email.com" | "ana.ferreira@email.com" | "nova@email.com" | "nova@email.com" |
| Senha | "Senha@2026" | "123456" | "Senha@2026" | "Senha@2026" | "Senha@2026" |
| Confirmação de senha | "Senha@2026" | "123456" | "Senha@2026" | "Senha@2025" | "Senha@2026" |
| Cadastro realizado | Sim | Não | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim — senha fraca | Sim — e-mail já cadastrado | Sim — senhas não coincidem | Sim — campo nome obrigatório |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos válidos | Cadastro realizado | A verificar | P |
| Regra 2 | Senha fraca | Erro de senha insuficiente | A verificar | P |
| Regra 3 | E-mail duplicado | Erro de e-mail já cadastrado | A verificar | P |
| Regra 4 | Confirmação diferente | Erro de senhas diferentes | A verificar | P |
| Regra 5 | Nome em branco | Campo obrigatório destacado | A verificar | P |