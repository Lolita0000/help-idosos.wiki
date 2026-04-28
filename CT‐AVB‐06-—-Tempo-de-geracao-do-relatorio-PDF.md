**Responsável:** Anna Julia Curcio Marques

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-06 |
| Titulo | Tempo de geracao do relatorio PDF |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF12 — Geracao assincrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema gera o PDF dentro do limite de 10 segundos definido na especificacao.

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do limite | 9 segundos | PDF disponibilizado dentro do prazo |
| No limite | 10 segundos | PDF disponibilizado no limite |
| Acima do limite | 11 segundos | Timeout exibido ao usuario |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 9s | PDF disponibilizado | A verificar | P |
| 2 | 10s | PDF disponibilizado no limite | A verificar | P |
| 3 | 11s | Mensagem de timeout | A verificar | P |