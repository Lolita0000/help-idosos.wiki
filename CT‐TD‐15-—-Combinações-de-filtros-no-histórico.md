**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-15 |
| Título | Combinações de filtros no histórico |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T38 - Filtrar histórico por categoria |
| Requisito | R8 - HU-08 Visualizar histórico |
| Modo de Falha | F9 - Filtro por categoria incorreto |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P - Pendente |

### Objetivo
Verificar se o sistema exibe corretamente os registros do histórico para todas as combinações de filtros por categoria e autor.

### Condição Inicial
Usuário `Carlos Silva` autenticado no workspace "Cuidados da Vovó Rosa" acessando a aba "Histórico". O workspace possui os seguintes registros ativos:
- `ENT-001` — Categoria: "Medicação", Autor: "Carlos Silva"
- `ENT-002` — Categoria: "Consulta", Autor: "Maria Souza"
- `ENT-003` — Categoria: "Medicação", Autor: "Maria Souza"
- `ENT-004` — Categoria: "Humor", Autor: "Carlos Silva"

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Filtro por categoria | "Medicação" | Nenhum | "Medicação" | Nenhum |
| Filtro por autor | Nenhum | "Carlos Silva" | "Carlos Silva" | Nenhum |
| Registros encontrados | ENT-001 e ENT-003 | ENT-001 e ENT-004 | ENT-001 | ENT-001, ENT-002, ENT-003 e ENT-004 |
| Lista filtrada exibida | Sim | Sim | Sim | Não |
| Todos os registros exibidos | Não | Não | Não | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Filtro por categoria "Medicação" | Exibe ENT-001 e ENT-003 | A verificar | P |
| Regra 2 | Filtro por autor "Carlos Silva" | Exibe ENT-001 e ENT-004 | A verificar | P |
| Regra 3 | Filtro por categoria "Medicação" e autor "Carlos Silva" | Exibe apenas ENT-001 | A verificar | P |
| Regra 4 | Sem filtros | Exibe todos os registros ativos | A verificar | P |