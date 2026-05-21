**Responsável:** Derick Rangel Cordeiro de Oliveira

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-14 |
| Título | Verificação do timestamp gerado pelo servidor |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF35 — Timestamp gerado pelo servidor |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F35 — Timestamp manipulado pelo cliente |
| Responsável | Derick Rangel Cordeiro de Oliveira |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema sempre utiliza o timestamp gerado pelo servidor, ignorando o horário do dispositivo do usuário.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Relógio do dispositivo correto | Sistema registra o timestamp do servidor |
| Inválida superior | Relógio do dispositivo adiantado em relação ao servidor | Sistema ignora o relógio do dispositivo e usa o timestamp do servidor |
| Inválida inferior | Relógio do dispositivo atrasado em relação ao servidor | Sistema ignora o relógio do dispositivo e usa o timestamp do servidor |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | Relógio do dispositivo com 0 segundos de diferença | Timestamp do servidor registrado |
| Válida | Relógio do dispositivo com +1 minuto de diferença | Timestamp do servidor registrado |
| Inválida superior | Relógio do dispositivo adiantado em +1 hora | Timestamp do servidor registrado |
| Inválida superior | Relógio do dispositivo adiantado em +1 ano | Timestamp do servidor registrado |
| Inválida inferior | Relógio do dispositivo atrasado em -1 hora | Timestamp do servidor registrado |
| Inválida inferior | Relógio do dispositivo atrasado em -1 ano | Timestamp do servidor registrado |

### Casos de Teste

| Caso | Relógio do dispositivo | Resultado Esperado | Resultado Obtido | Estado |
|------|----------------------|-------------------|------------------|--------|
| 1 | Horário correto | Timestamp do servidor registrado | A verificar | P |
| 2 | +1 minuto adiantado | Timestamp do servidor registrado | A verificar | P |
| 3 | +1 hora adiantado | Timestamp do servidor registrado | A verificar | P |
| 4 | +1 ano adiantado | Timestamp do servidor registrado | A verificar | P |
| 5 | -1 hora atrasado | Timestamp do servidor registrado | A verificar | P |
| 6 | -1 ano atrasado | Timestamp do servidor registrado | A verificar | P |