**Responsável:** Pedro Antonio Aires Coelho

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