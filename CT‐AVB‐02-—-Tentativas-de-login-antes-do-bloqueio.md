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

### Valores de Borda

| Limite | Tentativas | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do limite | 4 tentativas erradas | Sistema não bloqueia |
| No limite | 5 tentativas erradas | Sistema bloqueia a conta |
| Acima do limite | 6 tentativas erradas | Conta já bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 4 erradas | Conta não bloqueada | A verificar | P |
| 2 | 5 erradas | Conta bloqueada por 15 min | A verificar | P |
| 3 | 6 erradas | Mensagem de conta bloqueada | A verificar | P |