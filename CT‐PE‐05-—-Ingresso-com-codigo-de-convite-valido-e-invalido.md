**Responsável:** Anna Julia Curcio Marques

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-05 |
| Titulo | Ingresso com codigo de convite valido e invalido |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T11 — Ingressar com convite valido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema aceita apenas codigos de convite validos e dentro do prazo, rejeitando codigos expirados ou inexistentes.

### Particoes de Equivalencia

| Classe | Tipo | Codigo | Resultado Esperado |
|--------|------|--------|-------------------|
| Classe 1 | Valida | Codigo valido dentro do prazo | Usuario adicionado ao workspace |
| Classe 2 | Invalida | Codigo expirado | Mensagem de codigo expirado |
| Classe 3 | Invalida | Codigo inexistente | Mensagem de codigo invalido |
| Classe 4 | Invalida | Campo em branco | Mensagem de campo obrigatorio |

### Casos de Teste

| Caso | Codigo | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | ELC-38XZ (valido) | Ingresso realizado | Ingresso realizado | P |
| 2 | Codigo expirado | Mensagem de expiracao | Mensagem exibida | P |
| 3 | ZZZ-9999 (invalido) | Mensagem de codigo invalido | Mensagem exibida | P |
| 4 | (em branco) | Campo obrigatorio | Mensagem exibida | P |