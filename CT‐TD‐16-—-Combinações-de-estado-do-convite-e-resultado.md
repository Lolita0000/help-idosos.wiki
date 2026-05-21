**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-16 |
| Título | Combinações de estado do convite e resultado de ingresso |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF39 - Código de convite expirado |
| Requisito | R3 - HU-03 Entrar por convite |
| Modo de Falha | F39 - Código de convite expirado aceito |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P - Pendente |

### Objetivo
Verificar todas as combinações de estado do código de convite e o resultado esperado do sistema ao tentar ingressar em um workspace.

### Condição Inicial
Usuário `Maria Souza` autenticado no sistema com o modal de convite aberto. Os seguintes códigos estão cadastrados no sistema:
- `ELC-38XZ` — código válido, gerado há 30 minutos, dentro do prazo de 24 horas
- `ELC-00XX` — código expirado, gerado há mais de 24 horas
- `ZZZ-9999` — código inexistente no banco de dados

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Código informado | "ELC-38XZ" | "ELC-00XX" | "ZZZ-9999" | (em branco) |
| Código existe no banco | Sim | Sim | Não | Não se aplica |
| Código dentro do prazo | Sim | Não | Não se aplica | Não se aplica |
| Ingresso realizado | Sim | Não | Não | Não |
| Mensagem exibida | Nenhuma — redirecionado ao workspace | "Este código de convite expirou. Solicite um novo código ao administrador." | "Código inválido. Verifique se o código foi digitado corretamente e tente novamente." | "Este campo é obrigatório." |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Código "ELC-38XZ" válido e dentro do prazo | Ingresso realizado no workspace | A verificar | P |
| Regra 2 | Código "ELC-00XX" válido mas expirado | Mensagem de código expirado | A verificar | P |
| Regra 3 | Código "ZZZ-9999" inexistente | Mensagem de código inválido | A verificar | P |
| Regra 4 | Campo de código em branco | Mensagem de campo obrigatório | A verificar | P |