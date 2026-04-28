**Responsável:** Pedro Antonio Aires Coelho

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
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema bloqueia a conta apos exatamente 5 tentativas incorretas de login.

### Valores de Borda

| Limite | Tentativas | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do limite | 4 tentativas erradas | Sistema nao bloqueia |
| No limite | 5 tentativas erradas | Sistema bloqueia a conta |
| Acima do limite | 6 tentativas erradas | Conta ja bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 4 erradas | Conta nao bloqueada | A verificar | P |
| 2 | 5 erradas | Conta bloqueada por 15 min | A verificar | P |
| 3 | 6 erradas | Mensagem de conta bloqueada | A verificar | P |