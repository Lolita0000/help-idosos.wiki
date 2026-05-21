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
| Classe 1 | Válida — usuário é membro comum e não possui vínculo administrativo com nenhum workspace | Membro comum sem workspace | Exclusão realizada com sucesso |
| Classe 2 | Inválida — usuário é administrador de workspace com outros membros ativos sem ter transferido a administração | Admin com membros ativos | Exclusão bloqueada até transferência da administração |
| Classe 3 | Válida — usuário é administrador mas não possui outros membros ativos no workspace | Admin sem outros membros | Exclusão realizada com sucesso |


### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro sem workspace | Exclusão realizada | Exclusão concluída | P |
| 2 | Admin com membros | Bloqueio com aviso | Aviso exibido corretamente | P |
| 3 | Admin sem membros | Exclusão realizada | Exclusão concluída | P |