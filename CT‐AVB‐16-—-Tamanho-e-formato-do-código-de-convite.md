**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-16 |
| Título | Tamanho e formato do código de convite |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T13 — Ingressar com convite inválido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho e formato do código de convite.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Código com menos de 8 caracteres | Sistema rejeita o código |
| Válida | Código com exatamente 8 caracteres no formato ELC-XXXX | Sistema aceita e verifica o código no banco |
| Inválida superior | Código com mais de 8 caracteres | Sistema rejeita o código |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 6 caracteres | Código rejeitado |
| Inválida inferior | 7 caracteres | Código rejeitado |
| Válida | 8 caracteres (ELC-XXXX) | Código verificado no banco |
| Inválida superior | 9 caracteres | Código rejeitado |
| Inválida superior | 10 caracteres | Código rejeitado |

### Casos de Teste

| Caso | Código | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | ELC-12 (6 chars) | Código rejeitado | A verificar | P |
| 2 | ELC-123 (7 chars) | Código rejeitado | A verificar | P |
| 3 | ELC-1234 (8 chars) | Verificado no banco | A verificar | P |
| 4 | ELC-12345 (9 chars) | Código rejeitado | A verificar | P |
| 5 | ELC-123456 (10 chars) | Código rejeitado | A verificar | P |