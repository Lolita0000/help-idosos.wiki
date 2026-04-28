**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-03 |
| Titulo | Combinacoes de campos obrigatorios na entrada do diario |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T17 — Registrar entrada sem campos obrigatorios |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F40 — Entrada com campos em branco |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Titulo preenchido | Sim | Nao | Sim | Nao |
| Descricao preenchida | Sim | Sim | Nao | Nao |
| Categoria selecionada | Sim | Sim | Sim | Nao |
| Entrada salva | Sim | Nao | Nao | Nao |
| Mensagem de erro | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os campos preenchidos | Entrada salva com sucesso | A verificar | P |
| Regra 2 | Titulo em branco | Erro no campo titulo | A verificar | P |
| Regra 3 | Descricao em branco | Erro no campo descricao | A verificar | P |
| Regra 4 | Todos em branco | Erros em todos os campos | A verificar | P |