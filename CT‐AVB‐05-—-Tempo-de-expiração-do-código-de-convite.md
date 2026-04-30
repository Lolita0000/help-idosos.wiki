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

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiração | 23h59min após geração | Código aceito |
| No limite | 24h exatas após geração | Código recusado |
| Após expiração | 24h01min após geração | Código recusado |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 23h59min | Ingresso realizado | A verificar | P |
| 2 | 24h exatas | Código expirado | A verificar | P |
| 3 | 24h01min | Código expirado | A verificar | P |