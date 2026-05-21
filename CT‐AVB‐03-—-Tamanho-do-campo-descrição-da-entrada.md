**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-03 |
| Título | Tamanho do campo descrição da entrada |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T16 — Registrar entrada com sucesso |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F40 — Entrada com campos em branco |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho do campo descrição. 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Descrição em branco (0 caracteres) | Sistema rejeita, campo obrigatório |
| Válida | Descrição entre 1 e 2000 caracteres | Sistema aceita a entrada |
| Inválida superior | Descrição com mais de 2000 caracteres | Sistema rejeita a entrada |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 0 caracteres | Sistema rejeita, campo obrigatório |
| Inválida inferior | 1 caractere | Sistema aceita |
| Válida | 1 caractere | Sistema aceita |
| Válida | 2000 caracteres | Sistema aceita |
| Inválida superior | 2001 caracteres | Sistema rejeita |
| Inválida superior | 2002 caracteres | Sistema rejeita |

### Casos de Teste

| Caso | Descrição | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-----------|-------------------|------------------|--------|
| 1 | Em branco | 0 | Campo obrigatório | A verificar | P |
| 2 | Um caractere | 1 | Entrada aceita | A verificar | P |
| 3 | Texto longo | 2000 | Entrada aceita | A verificar | P |
| 4 | Texto muito longo | 2001 | Entrada rejeitada | A verificar | P |
| 5 | Texto muito longo | 2002 | Entrada rejeitada | A verificar | P |