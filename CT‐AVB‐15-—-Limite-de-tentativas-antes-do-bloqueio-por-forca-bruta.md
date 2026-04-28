**Responsável:** Leticia Rodrigues de Souza

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-15 |
| Titulo | Limite de tentativas antes do bloqueio por forca bruta |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF36 — Bloqueio por forca bruta |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F36 — Sem bloqueio por forca bruta |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Tentativas | Resultado Esperado |
|--------|-----------|-------------------|
| Abaixo do limite | 4 tentativas erradas | Conta nao bloqueada |
| No limite | 5 tentativas erradas | Conta bloqueada por 15 min |
| Acima do limite | 6 tentativas erradas | Conta ja bloqueada |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 4 erradas | Nao bloqueada | A verificar | P |
| 2 | 5 erradas | Bloqueada por 15 min | A verificar | P |
| 3 | 6 erradas | Ja bloqueada | A verificar | P |