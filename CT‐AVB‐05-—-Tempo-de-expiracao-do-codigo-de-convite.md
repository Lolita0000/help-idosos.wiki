**Responsável:** Anna Julia Curcio Marques

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-05 |
| Titulo | Tempo de expiracao do codigo de convite |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF14 — Convite por nao-admin |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites do prazo de validade do codigo de convite (24 horas).

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiracao | 23h59min apos geracao | Codigo aceito |
| No limite | 24h exatas apos geracao | Codigo recusado |
| Apos expiracao | 24h01min apos geracao | Codigo recusado |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 23h59min | Ingresso realizado | A verificar | P |
| 2 | 24h exatas | Codigo expirado | A verificar | P |
| 3 | 24h01min | Codigo expirado | A verificar | P |