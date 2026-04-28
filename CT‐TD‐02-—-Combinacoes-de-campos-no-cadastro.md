**Responsável:** Pedro Antonio Aires Coelho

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