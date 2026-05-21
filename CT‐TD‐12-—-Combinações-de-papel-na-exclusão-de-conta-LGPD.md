**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-12 |
| Título | Combinações de papel na exclusão de conta LGPD |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T23 - Exclusão bloqueada para admin com membros |
| Requisito | R5 - HU-05 Solicitar exclusão de dados LGPD |
| Modo de Falha | F29 - Admin sem transferência |
| Responsável | Jair Ramos Santos |
| Estado | P - Pendente |

### Objetivo
Verificar o comportamento do sistema para diferentes combinações de papel de usuário no fluxo de exclusão de conta.

### Condição Inicial
Usuários cadastrados no sistema:
- `Carlos Silva` — membro comum do workspace "Cuidados da Vovó Rosa", sem papel administrativo
- `João Admin` — administrador do workspace "Cuidados da Vovó Rosa" com 3 membros ativos
- `Maria Admin` — administradora do workspace "Meu Diário de Saúde" sem outros membros ativos

Todos os usuários estão autenticados e acessam "Minha Conta" > "Privacidade e Dados" para iniciar o fluxo de exclusão e confirmam a ação no modal.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|----------|---------|---------|---------|
| Usuário | "Carlos Silva" (membro comum) | "João Admin" (admin com membros) | "Maria Admin" (admin sem membros) |
| Usuário é administrador | Não | Sim | Sim |
| Workspace tem membros ativos | Não se aplica | Sim | Não |
| Exclusão realizada | Sim | Não | Sim |
| Mensagem exibida | "Sua conta e todos os dados associados foram removidos com sucesso." | "Você é administrador de um workspace com membros ativos. Transfira a administração antes de prosseguir." | "Sua conta e todos os dados associados foram removidos com sucesso." |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva (membro comum) solicita exclusão | Conta excluída com sucesso | A verificar | P |
| Regra 2 | João Admin (admin com membros) solicita exclusão | Aviso de bloqueio exibido | A verificar | P |
| Regra 3 | Maria Admin (admin sem membros) solicita exclusão | Conta excluída com sucesso | A verificar | P |