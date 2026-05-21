**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-06 |
| Título | Tempo de geração do relatório PDF |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF12 — Geração assíncrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsável | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema gera o PDF dentro do limite de 10 segundos definido na especificação.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Geração concluída em até 10 segundos | PDF disponibilizado ao usuário dentro do prazo |
| Inválida superior | Geração ultrapassa 10 segundos | Sistema exibe mensagem de timeout ao usuário |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | 9 segundos | PDF disponibilizado |
| Válida | 10 segundos | PDF disponibilizado no limite |
| Inválida superior | 11 segundos | Mensagem de timeout |
| Inválida superior | 12 segundos | Mensagem de timeout |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 9s | PDF disponibilizado | A verificar | P |
| 2 | 10s | PDF disponibilizado no limite | A verificar | P |
| 3 | 11s | Mensagem de timeout | A verificar | P |
| 4 | 12s | Mensagem de timeout | A verificar | P |