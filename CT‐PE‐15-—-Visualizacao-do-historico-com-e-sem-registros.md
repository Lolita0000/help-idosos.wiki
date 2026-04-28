**Responsável:** Leticia Rodrigues de Souza

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-15 |
| Titulo | Visualizacao do historico com e sem registros |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T36 — Visualizar historico com registros |
| Requisito | R8 — HU-08 Visualizar historico |
| Modo de Falha | F8 — Historico exibe registros deletados |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Particoes de Equivalencia

| Classe | Tipo | Situacao | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Valida | Workspace com registros ativos | Lista de registros exibida |
| Classe 2 | Valida | Workspace sem registros | Mensagem de historico vazio |
| Classe 3 | Invalida | Registro com status deleted | Nao aparece no historico |
| Classe 4 | Invalida | Usuario nao membro | HTTP 403 retornado |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Com registros ativos | Lista exibida | Lista exibida | P |
| 2 | Sem registros | Mensagem de vazio | Mensagem exibida | P |
| 3 | Registros deletados | Nao aparecem | Nao exibidos | P |
| 4 | Nao membro | HTTP 403 | HTTP 403 retornado | P |