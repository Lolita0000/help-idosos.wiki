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

### Valores de Borda

| Limite | Membros | Resultado Esperado |
|--------|---------|-------------------|
| Mínimo | 1 membro (admin) | Workspace funcional |
| Limite inferior | 2 membros | Workspace funcional com colaboração |
| Limite superior definido | 50 membros | Workspace no limite |
| Acima do limite | 51 membros | Sistema avisa sobre limite |

### Casos de Teste

| Caso | Membros | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | 1 (admin) | Workspace funcional | A verificar | P |
| 2 | 2 | Colaboração funcionando | A verificar | P |
| 3 | 50 | No limite | A verificar | P |
| 4 | 51 | Aviso de limite | A verificar | P |