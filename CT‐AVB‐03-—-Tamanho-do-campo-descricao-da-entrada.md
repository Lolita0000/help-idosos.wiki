**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-03 |
| Titulo | Tamanho do campo descricao da entrada |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T16 — Registrar entrada com sucesso |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F40 — Entrada com campos em branco |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho do campo descricao.

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do minimo | 0 caracteres (em branco) | Sistema rejeita |
| Minimo valido | 1 caractere | Sistema aceita |
| Maximo valido | 2000 caracteres | Sistema aceita |
| Acima do maximo | 2001 caracteres | Sistema rejeita |

### Casos de Teste

| Caso | Descricao | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-----------|-------------------|------------------|--------|
| 1 | Em branco | 0 | Campo obrigatorio | A verificar | P |
| 2 | Um caractere | 1 | Entrada aceita | A verificar | P |
| 3 | Texto longo | 2000 | Entrada aceita | A verificar | P |
| 4 | Texto muito longo | 2001 | Entrada rejeitada | A verificar | P |