**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-18 |
| Título | Tempo máximo de geração do PDF |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF12 — Geração assíncrona de PDF |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F12 — PDF bloqueia a interface |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema gera o PDF dentro do limite máximo de 10 segundos e exibe timeout quando esse limite é ultrapassado.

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
| Inválida superior | 11 segundos | Timeout exibido |
| Inválida superior | 12 segundos | Timeout exibido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 9s | PDF disponibilizado | A verificar | P |
| 2 | 10s | PDF no limite | A verificar | P |
| 3 | 11s | Timeout exibido | A verificar | P |
| 4 | 12s | Timeout exibido | A verificar | P |