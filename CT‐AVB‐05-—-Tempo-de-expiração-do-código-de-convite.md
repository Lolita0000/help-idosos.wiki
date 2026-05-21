**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-05 |
| Título | Tempo de expiração do código de convite |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF14 — Convite por não-admin |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites do prazo de validade do código de convite (24 horas).

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Código utilizado em menos de 24 horas após a geração | Sistema aceita o código e adiciona o usuário ao workspace |
| Inválida superior | Código utilizado com 24 horas ou mais após a geração | Sistema rejeita o código como expirado |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | 23h59min após geração | Código aceito |
| Válida | 24h exatas após geração | Código recusado |
| Inválida superior | 24h01min após geração | Código recusado |
| Inválida superior | 24h02min após geração | Código recusado |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 23h59min | Ingresso realizado | A verificar | P |
| 2 | 24h exatas | Código expirado | A verificar | P |
| 3 | 24h01min | Código expirado | A verificar | P |
| 4 | 24h02min | Código expirado | A verificar | P |