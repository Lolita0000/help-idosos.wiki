**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-10 |
| Título | Combinações de condições para exclusão de conta |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Aceite |
| Referência | T21 - Solicitar exclusão de dados com confirmação |
| Requisito | R5 - HU-05 Solicitar exclusão de dados LGPD |
| Modo de Falha | F28 - LGPD dados incompletos |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P - Pendente |

### Objetivo
Verificar todas as combinações de condições que afetam o fluxo de exclusão de conta.

### Condição Inicial
Usuários cadastrados no sistema:
- `Carlos Silva` — membro comum do workspace "Cuidados da Vovó Rosa", sem papel administrativo
- `João Admin` — administrador do workspace "Cuidados da Vovó Rosa" com 3 membros ativos
- `Maria Admin` — administradora do workspace "Meu Diário de Saúde" que já transferiu a administração para outro membro

Todos os usuários estão autenticados e acessam "Minha Conta" > "Privacidade e Dados" para iniciar o fluxo de exclusão.

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Usuário | "Carlos Silva" (membro comum) | "Carlos Silva" (membro comum) | "Maria Admin" (admin com transferência realizada) | "João Admin" (admin sem transferência) |
| Usuário confirma exclusão | Sim | Não — clica em "Cancelar" | Sim | Sim |
| Usuário é admin com membros ativos | Não | Não | Não | Sim |
| Administração transferida | Não se aplica | Não se aplica | Sim | Não |
| Exclusão realizada | Sim | Não | Sim | Não |
| Mensagem exibida | "Sua conta e todos os dados associados foram removidos com sucesso." | Nenhuma — modal fechado | "Sua conta e todos os dados associados foram removidos com sucesso." | "Você é administrador de um workspace com membros ativos. Transfira a administração antes de prosseguir." |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Carlos Silva confirma exclusão da conta | Conta excluída com sucesso | A verificar | P |
| Regra 2 | Carlos Silva cancela exclusão da conta | Nenhuma alteração realizada | A verificar | P |
| Regra 3 | Maria Admin confirma exclusão após transferir administração | Conta excluída com sucesso | A verificar | P |
| Regra 4 | João Admin tenta excluir conta sem transferir administração | Aviso de bloqueio exibido | A verificar | P |