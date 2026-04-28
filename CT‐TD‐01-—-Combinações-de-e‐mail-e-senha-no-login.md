**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-01 |
| Título | Combinações de e-mail e senha no login |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T7 — Login com credenciais válidas |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F1 — Token JWT não validado |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar todas as combinações possíveis de e-mail e senha no processo de login.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| E-mail válido e cadastrado | Sim | Sim | Não | Não |
| Senha correta | Sim | Não | Sim | Não |
| Login realizado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim | Sim | Sim |
| Campos destacados | Não | Não | Não | Sim |

### Casos de Teste

| Caso | E-mail | Senha | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|-------|--------------------|------------------|--------|
| Regra 1 | Válido e cadastrado | Correta | Login realizado | A verificar | P |
| Regra 2 | Válido e cadastrado | Incorreta | Mensagem de erro | A verificar | P |
| Regra 3 | Não cadastrado | Qualquer | Mensagem de erro | A verificar | P |
| Regra 4 | Em branco | Em branco | Campos destacados | A verificar | P |