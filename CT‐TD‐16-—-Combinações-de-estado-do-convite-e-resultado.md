**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-TD-16 |
| Título | Combinações de estado do convite e resultado de ingresso |
| Técnica | Tabela de Decisão |
| Tipo | Teste de Controle de Falha |
| Referência | TF39 — Código de convite expirado |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Código existe no banco | Sim | Sim | Não | Não |
| Código dentro do prazo | Sim | Não | Sim | Não |
| Ingresso realizado | Sim | Não | Não | Não |
| Mensagem de erro exibida | Não | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Código válido e no prazo | Ingresso realizado | A verificar | P |
| Regra 2 | Código válido mas expirado | Mensagem de expiração | A verificar | P |
| Regra 3 | Código inexistente | Mensagem de inválido | A verificar | P |
| Regra 4 | Campo em branco | Campo obrigatório | A verificar | P |