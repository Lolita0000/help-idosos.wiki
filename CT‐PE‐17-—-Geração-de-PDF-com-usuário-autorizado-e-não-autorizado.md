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
| Classe 1 | Válida | Membro do workspace | PDF gerado com dados corretos |
| Classe 2 | Inválida | Não membro | HTTP 403 retornado |
| Classe 3 | Inválida | Membro de outro workspace | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuário | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | PDF gerado | PDF gerado corretamente | P |
| 2 | Não membro | HTTP 403 | HTTP 403 retornado | P |
| 3 | Membro de outro workspace | HTTP 403 | HTTP 403 retornado | P |