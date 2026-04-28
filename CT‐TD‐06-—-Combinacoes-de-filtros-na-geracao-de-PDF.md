**Responsável:** Anna Julia Curcio Marques

| Campo | Descricao |
|-------|-----------|
| ID | CT-TD-06 |
| Titulo | Combinacoes de filtros na geracao de PDF |
| Tecnica | Tabela de Decisao |
| Tipo | Teste de Aceite |
| Referencia | T43 — PDF disponibilizado para download |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F11 — PDF com dados de workspace errado |
| Responsavel | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema para todas as combinacoes de filtros e condicoes na geracao do relatorio PDF.

### Tabela de Decisao

| Condicao | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|----------|---------|---------|---------|---------|
| Periodo preenchido | Sim | Nao | Sim | Sim |
| Registros no periodo | Sim | Sim | Nao | Sim |
| Usuario membro do workspace | Sim | Sim | Sim | Nao |
| PDF gerado | Sim | Nao | Nao | Nao |
| Mensagem de erro | Nao | Sim | Sim | Sim |

### Casos de Teste

| Caso | Descricao | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| Regra 1 | Todos os filtros validos e com registros | PDF gerado | A verificar | P |
| Regra 2 | Periodo nao preenchido | Erro de campo obrigatorio | A verificar | P |
| Regra 3 | Periodo sem registros | Mensagem de ausencia de dados | A verificar | P |
| Regra 4 | Usuario nao membro | HTTP 403 retornado | A verificar | P |