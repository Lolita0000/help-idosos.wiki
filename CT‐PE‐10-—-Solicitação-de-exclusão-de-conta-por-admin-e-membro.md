**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-10 |
| Título | Solicitação de exclusão de conta por admin e membro |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T23 — Exclusão bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusão de dados LGPD |
| Modo de Falha | F29 — Admin exclui conta sem transferir |
| Responsável | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema bloqueia a exclusão de conta para administradores com membros ativos e permite para os demais casos.

### Partições de Equivalência

| Classe | Tipo | Usuário | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Válida | Membro comum sem workspace | Exclusão realizada |
| Classe 2 | Inválida | Admin com membros ativos | Bloqueado até transferência |
| Classe 3 | Válida | Admin sem outros membros | Exclusão realizada |

### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro sem workspace | Exclusão realizada | Exclusão concluída | P |
| 2 | Admin com membros | Bloqueio com aviso | Aviso exibido corretamente | P |
| 3 | Admin sem membros | Exclusão realizada | Exclusão concluída | P |