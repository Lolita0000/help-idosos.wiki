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

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho do conteúdo editado.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Conteúdo vazio (0 caracteres) | Sistema rejeita, campo obrigatório |
| Válida | Conteúdo entre 1 e 2000 caracteres | Sistema aceita a edição |
| Inválida superior | Conteúdo com mais de 2000 caracteres | Sistema rejeita a edição |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 0 caracteres | Campo obrigatório |
| Válida | 1 caractere | Edição aceita |
| Válida | 2000 caracteres | Edição aceita |
| Inválida superior | 2001 caracteres | Edição rejeitada |
| Inválida superior | 2002 caracteres | Edição rejeitada |

### Casos de Teste

| Caso | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | 0 | Campo obrigatório | A verificar | P |
| 2 | 1 | Edição aceita | A verificar | P |
| 3 | 2000 | Edição aceita | A verificar | P |
| 4 | 2001 | Edição rejeitada | A verificar | P |
| 5 | 2002 | Edição rejeitada | A verificar | P |