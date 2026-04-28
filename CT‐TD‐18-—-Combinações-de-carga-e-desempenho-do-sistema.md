**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-18 |
| Título | Combinações de carga e desempenho do sistema |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF43 — Carga com 1000 usuários simultâneos |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F43 — Escalabilidade insuficiente |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuários simultâneos até 100 | Sim | Não | Não |
| Usuários simultâneos até 1000 | Não | Sim | Não |
| Usuários simultâneos acima de 1000 | Não | Não | Sim |
| Tempo de resposta dentro do limite | Sim | Sim | Não |
| Degradação de desempenho | Não | Não | Sim |

### Casos de Teste

| Caso | Usuários | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|-------------------|------------------|--------|
| Regra 1 | Até 100 | Tempo dentro do limite | A verificar | P |
| Regra 2 | Até 1000 | Tempo dentro do limite | A verificar | P |
| Regra 3 | Acima de 1000 | Degradação identificada | A verificar | P |