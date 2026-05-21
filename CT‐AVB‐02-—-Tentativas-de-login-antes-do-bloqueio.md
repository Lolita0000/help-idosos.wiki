**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-02 |
| Título | Tentativas de login antes do bloqueio |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF4 — Token após logout |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F36 — Sem bloqueio por força bruta |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema bloqueia a conta após exatamente 5 tentativas incorretas de login. 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Menos de 5 tentativas consecutivas incorretas | Sistema não bloqueia a conta |
| Válida | Exatamente 5 tentativas consecutivas incorretas | Sistema bloqueia a conta por 15 minutos |
| Inválida superior | Mais de 5 tentativas consecutivas incorretas | Conta já bloqueada, sistema exibe mensagem de bloqueio |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 3 tentativas | Conta não bloqueada |
| Inválida inferior | 4 tentativas | Conta não bloqueada |
| Válida | 5 tentativas | Conta bloqueada por 15 minutos |
| Válida | 6 tentativas | Conta bloqueada por 15 minutos |
| Inválida superior | 7 tentativas | Mensagem de conta já bloqueada |
| Inválida superior | 8 tentativas | Mensagem de conta já bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 3 erradas | Conta não bloqueada | A verificar | P |
| 2 | 4 erradas | Conta não bloqueada | A verificar | P |
| 3 | 5 erradas | Conta bloqueada por 15 minutos | A verificar | P |
| 4 | 6 erradas | Conta bloqueada por 15 minutos | A verificar | P |
| 5 | 7 erradas | Mensagem de conta já bloqueada | A verificar | P |
| 6 | 8 erradas | Mensagem de conta já bloqueada | A verificar | P |