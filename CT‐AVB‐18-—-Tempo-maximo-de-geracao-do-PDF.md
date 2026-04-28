**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-18 |
| Titulo | Tempo maximo de geracao do PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF12 — Geracao assincrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 9 segundos | PDF disponibilizado no prazo |
| No limite | 10 segundos | PDF disponibilizado no limite |
| Acima do limite | 11 segundos | Timeout exibido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 9s | PDF disponibilizado | A verificar | P |
| 2 | 10s | PDF no limite | A verificar | P |
| 3 | 11s | Timeout exibido | A verificar | P |