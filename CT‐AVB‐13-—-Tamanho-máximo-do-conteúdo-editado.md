**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-13 |
| Título | Tamanho máximo do conteúdo editado |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T26 — Editar registro como autor |
| Requisito | R6 — HU-06 Editar registro |
| Modo de Falha | F32 — Edição sem indicação visual |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Caracteres | Resultado Esperado |
|--------|-----------|-------------------|
| Mínimo válido | 1 | Edição aceita |
| Máximo válido | 2000 | Edição aceita |
| Acima do máximo | 2001 | Edição rejeitada |
| Em branco | 0 | Campo obrigatório |

### Casos de Teste

| Caso | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Campo obrigatório | A verificar | P |
| 2 | 1 | Edição aceita | A verificar | P |
| 3 | 2000 | Edição aceita | A verificar | P |
| 4 | 2001 | Edição rejeitada | A verificar | P |