**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-11 |
| Título | Criação de workspace com dados válidos e inválidos |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T1 — Criar workspace com dados válidos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema cria o workspace corretamente quando todos os campos são preenchidos e bloqueia quando campos obrigatórios estão ausentes.

### Partições de Equivalência

| Classe | Tipo | Dados | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Válida — todos os campos obrigatórios preenchidos corretamente | Nome e sujeito preenchidos | Workspace criado com sucesso |
| Classe 2 | Inválida — campo obrigatório do sujeito acompanhado não preenchido | Nome preenchido sem sujeito | Sistema bloqueia e destaca campo do sujeito |
| Classe 3 | Inválida — campo obrigatório do nome do workspace não preenchido | Sujeito preenchido sem nome | Sistema bloqueia e destaca campo do nome |
| Classe 4 | Inválida — nenhum campo obrigatório preenchido | Todos os campos vazios | Sistema bloqueia e destaca todos os campos obrigatórios |


### Casos de Teste

| Caso | Nome | Sujeito | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | Cuidados Sr João | Sr João | Workspace criado | Workspace criado | P |
| 2 | Cuidados Sr João | (vazio) | Campo sujeito destacado | Campo destacado | P |
| 3 | (vazio) | Sr João | Campo nome destacado | Campo destacado | P |
| 4 | (vazio) | (vazio) | Ambos os campos destacados | Campos destacados | P |