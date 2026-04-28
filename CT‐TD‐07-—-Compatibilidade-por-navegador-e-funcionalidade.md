**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-07 |
| Título | Compatibilidade por navegador e funcionalidade |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF17 — Compatibilidade entre navegadores |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F17 — Incompatibilidade com Firefox ou Edge |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar se todas as funcionalidades principais operam corretamente nos três navegadores suportados.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Navegador Chrome | Sim | Não | Não |
| Navegador Firefox | Não | Sim | Não |
| Navegador Edge | Não | Não | Sim |
| Funcionalidades operando | Sim | Sim | Sim |
| Erros encontrados | Não | A verificar | A verificar |

### Casos de Teste

| Caso | Navegador | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Chrome | Todas funcionalidades ok | A verificar | P |
| Regra 2 | Firefox | Todas funcionalidades ok | A verificar | P |
| Regra 3 | Edge | Todas funcionalidades ok | A verificar | P |