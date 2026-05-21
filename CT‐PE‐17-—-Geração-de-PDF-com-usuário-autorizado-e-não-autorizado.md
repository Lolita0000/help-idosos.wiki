**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-17 |
| Título | Geração de PDF com usuário autorizado e não autorizado |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Controle de Falha |
| Referência | TF11 — PDF com dados do workspace correto |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F11 — PDF com dados de workspace errado |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Partições de Equivalência

| Classe | Tipo | Usuário | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Válida — usuário possui vínculo ativo como membro do workspace cujo PDF está sendo gerado | Membro do workspace | PDF gerado com dados corretos |
| Classe 2 | Inválida — usuário autenticado mas sem vínculo com nenhum workspace | Não membro | HTTP 403 retornado |
| Classe 3 | Inválida — usuário é membro de outro workspace e tenta gerar PDF de um workspace do qual não faz parte | Membro de outro workspace | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | PDF gerado | PDF gerado corretamente | P |
| 2 | Não membro | HTTP 403 | HTTP 403 retornado | P |
| 3 | Membro de outro workspace | HTTP 403 | HTTP 403 retornado | P |