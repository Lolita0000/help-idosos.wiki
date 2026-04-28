**Responsável:** Leticia Rodrigues de Souza

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-16 |
| Titulo | Ingresso com convite valido expirado e invalido |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Particoes de Equivalencia

| Classe | Tipo | Codigo | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Valida | Codigo valido e dentro do prazo | Ingresso realizado |
| Classe 2 | Invalida | Codigo expirado (mais de 24h) | Mensagem de expiracao |
| Classe 3 | Invalida | Codigo inexistente | Mensagem de codigo invalido |

### Casos de Teste

| Caso | Codigo | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | Valido dentro do prazo | Ingresso realizado | Ingresso realizado | P |
| 2 | Expirado | Mensagem de expiracao | Mensagem exibida | P |
| 3 | Inexistente | Mensagem de invalido | Mensagem exibida | P |