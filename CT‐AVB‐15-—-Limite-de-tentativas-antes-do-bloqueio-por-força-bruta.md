**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-15 |
| Título | Limite de tentativas antes do bloqueio por força bruta |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF36 — Bloqueio por força bruta |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F36 — Sem bloqueio por força bruta |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Tentativas | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do limite | 4 tentativas erradas | Conta não bloqueada |
| No limite | 5 tentativas erradas | Conta bloqueada por 15 min |
| Acima do limite | 6 tentativas erradas | Conta já bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 4 erradas | Não bloqueada | A verificar | P |
| 2 | 5 erradas | Bloqueada por 15 min | A verificar | P |
| 3 | 6 erradas | Já bloqueada | A verificar | P |