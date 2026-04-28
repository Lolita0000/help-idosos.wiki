**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-17 |
| Titulo | Geracao de PDF com usuario autorizado e nao autorizado |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Controle de Falha |
| Referencia | TF11 — PDF com dados do workspace correto |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F11 — PDF com dados de workspace errado |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Particoes de Equivalencia

| Classe | Tipo | Usuario | Resultado Esperado |
|--------|------|---------|-------------------|
| Classe 1 | Valida | Membro do workspace | PDF gerado com dados corretos |
| Classe 2 | Invalida | Nao membro | HTTP 403 retornado |
| Classe 3 | Invalida | Membro de outro workspace | HTTP 403 retornado |

### Casos de Teste

| Caso | Usuario | Resultado Esperado | Resultado Obtido | Estado |
|------|---------|-------------------|------------------|--------|
| 1 | Membro ativo | PDF gerado | PDF gerado corretamente | P |
| 2 | Nao membro | HTTP 403 | HTTP 403 retornado | P |
| 3 | Membro de outro workspace | HTTP 403 | HTTP 403 retornado | P |