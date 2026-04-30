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

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do mínimo | 0 caracteres (em branco) | Sistema rejeita |
| Mínimo válido | 1 caractere | Sistema aceita |
| Máximo válido | 2000 caracteres | Sistema aceita |
| Acima do máximo | 2001 caracteres | Sistema rejeita |

### Casos de Teste

| Caso | Descrição | Caracteres | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-----------|-------------------|------------------|--------|
| 1 | Em branco | 0 | Campo obrigatório | A verificar | P |
| 2 | Um caractere | 1 | Entrada aceita | A verificar | P |
| 3 | Texto longo | 2000 | Entrada aceita | A verificar | P |
| 4 | Texto muito longo | 2001 | Entrada rejeitada | A verificar | P |