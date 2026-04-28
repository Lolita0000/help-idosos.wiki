**Responsável:** Leticia Rodrigues de Souza

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-16 |
| Titulo | Combinacoes de estado do convite e resultado de ingresso |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Controle de Falha |
| Referencia | TF39 — Codigo de convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Codigo existe no banco | Sim | Sim | Nao | Nao |
| Codigo dentro do prazo | Sim | Nao | Sim | Nao |
| Ingresso realizado | Sim | Nao | Nao | Nao |
| Mensagem de erro exibida | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Codigo valido e no prazo | Ingresso realizado | A verificar | P |
| Regra 2 | Codigo valido mas expirado | Mensagem de expiracao | A verificar | P |
| Regra 3 | Codigo inexistente | Mensagem de invalido | A verificar | P |
| Regra 4 | Campo em branco | Campo obrigatorio | A verificar | P |