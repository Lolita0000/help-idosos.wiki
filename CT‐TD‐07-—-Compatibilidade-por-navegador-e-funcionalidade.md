**Responsável:** Ana Luiza Rodrigues Machado

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-07 |
| Título | Compatibilidade por navegador e funcionalidade |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF17 - Compatibilidade entre navegadores |
| Requisito | R4 - HU-04 Registrar entrada no diário |
| Modo de Falha | F17 - Incompatibilidade com Firefox ou Edge |
| Responsável | Ana Luiza Rodrigues Machado |
| Estado | P - Pendente |

### Objetivo
Verificar se todas as funcionalidades principais operam corretamente nos três navegadores suportados.

### Condição Inicial
Usuário autenticado no sistema com a conta "ana.ferreira@email.com". Os testes devem ser executados individualmente em cada navegador na sua versão mais recente disponível, acessando o sistema via localhost.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Navegador utilizado | Google Chrome (versão mais recente) | Mozilla Firefox (versão mais recente) | Microsoft Edge (versão mais recente) |
| Login realizado | Sim | Sim | Sim |
| Criação de workspace | Sim | Sim | Sim |
| Registro de entrada no diário | Sim | Sim | Sim |
| Geração de PDF | Sim | Sim | Sim |
| Erros encontrados | Não | A verificar | A verificar |

### Casos de Teste

| Caso | Navegador | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Google Chrome (versão mais recente) | Todas funcionalidades ok | A verificar | P |
| Regra 2 | Mozilla Firefox (versão mais recente) | Todas funcionalidades ok | A verificar | P |
| Regra 3 | Microsoft Edge (versão mais recente) | Todas funcionalidades ok | A verificar | P |