**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-16 |
| Título | Ingresso com convite válido, expirado e inválido |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Partições de Equivalência

| Classe | Tipo | Código | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Válida | Código válido e dentro do prazo | Ingresso realizado |
| Classe 2 | Inválida | Código expirado (mais de 24h) | Mensagem de expiração |
| Classe 3 | Inválida | Código inexistente | Mensagem de código inválido |

### Casos de Teste

| Caso | Código | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Válido dentro do prazo | Ingresso realizado | Ingresso realizado | P |
| 2 | Expirado | Mensagem de expiração | Mensagem exibida | P |
| 3 | Inexistente | Mensagem de inválido | Mensagem exibida | P |