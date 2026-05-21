**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-05 |
| Título | Combinações de validade do código de convite |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T12 - Ingressar com convite expirado |
| Requisito | R3 - HU-03 Entrar por convite |
| Modo de Falha | F14 - Convite gerado por não-admin |
| Responsável | Anna Julia Curcio Marques |
| Estado | P - Pendente |

### Objetivo
Verificar todas as combinações possíveis de estado do código de convite e o resultado esperado do sistema.

### Condição Inicial
Usuário autenticado na tela inicial com o modal de convite aberto. O código "ELC-38XZ" existe no sistema e está dentro do prazo. O código "ELC-00XX" existe no sistema mas está expirado. O usuário ainda não é membro do workspace "Cuidados da Vovó Rosa".

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Código informado | "ELC-38XZ" | "ELC-00XX" | "ZZZ-9999" | (em branco) |
| Código existe no sistema | Sim | Sim | Não | Não |
| Código dentro do prazo | Sim | Não | Não se aplica | Não se aplica |
| Usuário já é membro | Não | Não | Não | Não |
| Ingresso realizado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim — código expirado | Sim — código inválido | Sim — campo obrigatório |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Código "ELC-38XZ" válido e dentro do prazo | Ingresso realizado | A verificar | P |
| Regra 2 | Código "ELC-00XX" válido mas expirado | Mensagem de expiração | A verificar | P |
| Regra 3 | Código "ZZZ-9999" inexistente | Mensagem de código inválido | A verificar | P |
| Regra 4 | Campo em branco | Mensagem de campo obrigatório | A verificar | P |