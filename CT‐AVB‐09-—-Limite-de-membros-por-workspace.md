**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-09 |
| Título | Limite de membros por workspace |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF21 — Acesso a workspace não autorizado |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F21 — Acesso a workspace não autorizado |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de quantidade de membros por workspace. 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida inferior | Workspace com apenas o administrador (1 membro) | Workspace funcional |
| Válida | Entre 2 e 50 membros | Workspace funcional com colaboração |
| Inválida superior | Mais de 50 membros | Sistema bloqueia ingresso e exibe aviso de limite |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida inferior | 1 membro | Workspace funcional |
| Válida | 2 membros | Workspace funcional com colaboração |
| Válida | 50 membros | Workspace no limite máximo |
| Inválida superior | 51 membros | Sistema bloqueia e exibe aviso de limite |
| Inválida superior | 52 membros | Sistema bloqueia e exibe aviso de limite |

### Casos de Teste

| Caso | Membros | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | 1 (admin) | Workspace funcional | A verificar | P |
| 2 | 2 | Colaboração funcionando | A verificar | P |
| 3 | 50 | Workspace no limite máximo | A verificar | P |
| 4 | 51 | Sistema bloqueia e exibe aviso de limite | A verificar | P |
| 5 | 52 | Sistema bloqueia e exibe aviso de limite | A verificar | P |