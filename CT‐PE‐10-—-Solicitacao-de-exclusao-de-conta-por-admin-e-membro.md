**Responsável:** Flavio Oliveira Morais Leite

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-10 |
| Titulo | Solicitacao de exclusao de conta por admin e membro |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T23 — Exclusao bloqueada para admin com membros |
| Requisito | R5 — HU-05 Solicitar exclusao de dados LGPD |
| Modo de Falha | F29 — Admin exclui conta sem transferir |
| Responsavel | Flavio Oliveira Morais Leite |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema bloqueia a exclusao de conta para administradores com membros ativos e permite para os demais casos.

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Membro comum sem workspace | Exclusao realizada |
| Classe 2 | Invalida | Admin com membros ativos | Bloqueado ate transferencia |
| Classe 3 | Valida | Admin sem outros membros | Exclusao realizada |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro sem workspace | Exclusao realizada | Exclusao concluida | P |
| 2 | Admin com membros | Bloqueio com aviso | Aviso exibido corretamente | P |
| 3 | Admin sem membros | Exclusao realizada | Exclusao concluida | P |