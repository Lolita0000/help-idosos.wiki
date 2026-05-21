**Responsável:** Anna Julia Curcio Marques

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-06 |
| Título | Geração de PDF com e sem registros |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T41 — Gerar PDF com registros disponíveis |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F13 — PDF gerado sem registros |
| Responsável | Anna Julia Curcio Marques |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema gera o PDF corretamente quando há registros e exibe mensagem adequada quando não há.

### Partições de Equivalência

| Classe | Tipo | Situação | Resultado Esperado |
|--------|------|----------|-------------------|
| Classe 1 | Válida — existem registros ativos no período selecionado | Workspace com registros no período | PDF gerado e disponibilizado |
| Classe 2 | Inválida — não existem registros ativos no workspace | Workspace sem nenhum registro | Mensagem de ausência de dados |
| Classe 3 | Inválida — existem registros no workspace mas nenhum no período selecionado | Período selecionado sem registros | Mensagem de ausência de dados |

### Casos de Teste

| Caso | Situação | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Com registros no período | PDF gerado | PDF gerado e baixado | P |
| 2 | Sem registros | Mensagem de ausência | Mensagem exibida | P |
| 3 | Período sem registros | Mensagem de ausência | Mensagem exibida | P |