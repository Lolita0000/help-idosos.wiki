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

### Objetivo
Verificar se o sistema bloqueia o login após exatamente 5 tentativas incorretas consecutivas por 15 minutos.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Menos de 5 tentativas consecutivas incorretas | Sistema não bloqueia o login |
| Válida | Exatamente 5 tentativas consecutivas incorretas | Sistema bloqueia o login por 15 minutos |
| Inválida superior | Mais de 5 tentativas consecutivas incorretas | Conta já bloqueada, timer reiniciado para 15 minutos |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 3 tentativas | Login não bloqueado |
| Inválida inferior | 4 tentativas | Login não bloqueado |
| Válida | 5 tentativas | Login bloqueado por 15 minutos |
| Válida | 6 tentativas | Timer reiniciado para 15 minutos |
| Inválida superior | 7 tentativas | Timer reiniciado para 15 minutos |
| Inválida superior | 8 tentativas | Timer reiniciado para 15 minutos |

### Casos de Teste

| Caso | Tentativas | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 3 erradas | Login não bloqueado | A verificar | P |
| 2 | 4 erradas | Login não bloqueado | A verificar | P |
| 3 | 5 erradas | Login bloqueado por 15 minutos | A verificar | P |
| 4 | 6 erradas | Timer reiniciado para 15 minutos | A verificar | P |
| 5 | 7 erradas | Timer reiniciado para 15 minutos | A verificar | P |
| 6 | 8 erradas | Timer reiniciado para 15 minutos | A verificar | P |