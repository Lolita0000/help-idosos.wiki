**Responsável:** Jair Ramos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-11 |
| Titulo | Criacao de workspace com dados validos e invalidos |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T1 — Criar workspace com dados validos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema cria o workspace corretamente quando todos os campos sao preenchidos e bloqueia quando campos obrigatorios estao ausentes.

### Particoes de Equivalencia

| Classe | Tipo | Dados | Resultado Esperado |
|--------|------|-------|-------------------|
| Classe 1 | Valida | Nome e sujeito preenchidos | Workspace criado com sucesso |
| Classe 2 | Invalida | Nome preenchido sem sujeito | Sistema bloqueia e destaca campo |
| Classe 3 | Invalida | Sujeito preenchido sem nome | Sistema bloqueia e destaca campo |
| Classe 4 | Invalida | Todos os campos vazios | Todos os campos destacados |

### Casos de Teste

| Caso | Nome | Sujeito | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | Cuidados Sr Joao | Sr Joao | Workspace criado | Workspace criado | P |
| 2 | Cuidados Sr Joao | (vazio) | Campo sujeito destacado | Campo destacado | P |
| 3 | (vazio) | Sr Joao | Campo nome destacado | Campo destacado | P |
| 4 | (vazio) | (vazio) | Ambos os campos destacados | Campos destacados | P |