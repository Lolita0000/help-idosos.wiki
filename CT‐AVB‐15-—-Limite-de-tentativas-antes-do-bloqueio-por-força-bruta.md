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
| Abaixo do limite | 4 tentativas erradas | Login não bloqueado |
| No limite | 5 tentativas erradas | Login bloqueado por 30 min |
| Acima do limite | 6 tentativas erradas | Timer resetado para 30 min |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 4 erradas | Login não bloqueado | A verificar | P |
| 2 | 5 erradas | Login bloqueado por 30 min | A verificar | P |
| 3 | 6 erradas (durante bloqueio) | Timer resetado para 30 min | A verificar | P |