**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-07 |
| Titulo | Compatibilidade por navegador e funcionalidade |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF17 — Compatibilidade entre navegadores |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F17 — Incompatibilidade com Firefox ou Edge |
| Responsavel | Ana Luiza Rodrigues Machado |
| Estado | P — Pendente |

### Objetivo
Verificar se todas as funcionalidades principais operam corretamente nos tres navegadores suportados.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Navegador Chrome | Sim | Nao | Nao |
| Navegador Firefox | Nao | Sim | Nao |
| Navegador Edge | Nao | Nao | Sim |
| Funcionalidades operando | Sim | Sim | Sim |
| Erros encontrados | Nao | A verificar | A verificar |

### Casos de Teste

| Caso | Navegador | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Chrome | Todas funcionalidades ok | A verificar | P |
| Regra 2 | Firefox | Todas funcionalidades ok | A verificar | P |
| Regra 3 | Edge | Todas funcionalidades ok | A verificar | P |