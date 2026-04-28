**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-13 |
| Titulo | Tamanho maximo do conteudo editado |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T26 — Editar registro como autor |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F32 — Edicao sem indicacao visual |
| Responsavel | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Caracteres | Resultado Esperado |
|--------|-----------|-------------------|
| Minimo valido | 1 | Edicao aceita |
| Maximo valido | 2000 | Edicao aceita |
| Acima do maximo | 2001 | Edicao rejeitada |
| Em branco | 0 | Campo obrigatorio |

### Casos de Teste

| Caso | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Campo obrigatorio | A verificar | P |
| 2 | 1 | Edicao aceita | A verificar | P |
| 3 | 2000 | Edicao aceita | A verificar | P |
| 4 | 2001 | Edicao rejeitada | A verificar | P |