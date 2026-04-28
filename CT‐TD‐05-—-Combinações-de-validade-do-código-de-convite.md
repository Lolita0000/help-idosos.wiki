**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-05 |
| Título | Combinações de validade do código de convite |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F14 — Convite gerado por não-admin |
| Responsável | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar todas as combinações possíveis de estado do código de convite e o resultado esperado do sistema.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Código existe no sistema | Sim | Sim | Não | Não |
| Código dentro do prazo | Sim | Não | Sim | Não |
| Usuário já é membro | Não | Não | Não | Não |
| Ingresso realizado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Código válido e dentro do prazo | Ingresso realizado | A verificar | P |
| Regra 2 | Código válido mas expirado | Mensagem de expiração | A verificar | P |
| Regra 3 | Código inexistente | Mensagem de código inválido | A verificar | P |
| Regra 4 | Campo em branco | Mensagem de campo obrigatório | A verificar | P |