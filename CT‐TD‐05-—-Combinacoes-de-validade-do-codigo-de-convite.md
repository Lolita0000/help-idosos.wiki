**Responsável:** Anna Julia Curcio Marques

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-05 |
| Titulo | Combinacoes de validade do codigo de convite |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T12 — Ingressar com convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F14 — Convite gerado por nao-admin |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar todas as combinacoes possiveis de estado do codigo de convite e o resultado esperado do sistema.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Codigo existe no sistema | Sim | Sim | Nao | Nao |
| Codigo dentro do prazo | Sim | Nao | Sim | Nao |
| Usuario ja e membro | Nao | Nao | Nao | Nao |
| Ingresso realizado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Codigo valido e dentro do prazo | Ingresso realizado | A verificar | P |
| Regra 2 | Codigo valido mas expirado | Mensagem de expiracao | A verificar | P |
| Regra 3 | Codigo inexistente | Mensagem de codigo invalido | A verificar | P |
| Regra 4 | Campo em branco | Mensagem de campo obrigatorio | A verificar | P |