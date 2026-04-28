**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-17 |
| Título | Combinações de acesso de membro removido |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF41 — Acesso de membro removido |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F41 — Membro removido acessa workspace |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário autenticado | Sim | Sim | Sim |
| Usuário é membro ativo | Sim | Não | Não |
| Token ainda válido | Sim | Sim | Não |
| Acesso permitido | Sim | Não | Não |
| HTTP 403 retornado | Não | Sim | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Membro ativo com token válido | Acesso concedido | A verificar | P |
| Regra 2 | Membro removido com token ainda válido | HTTP 403 | A verificar | P |
| Regra 3 | Membro removido com token expirado | HTTP 401 | A verificar | P |