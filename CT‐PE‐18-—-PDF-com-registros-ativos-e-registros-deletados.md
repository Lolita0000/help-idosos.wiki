**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-18 |
| Título | PDF com registros ativos e registros deletados |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T45 — PDF não inclui registros excluídos |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F42 — PDF com registros deletados |
| Responsável | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Partições de Equivalência

| Classe | Tipo | Registros | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Válida — workspace possui apenas registros com status ativo no período selecionado | Apenas registros ativos | PDF gerado com todos os registros ativos |
| Classe 2 | Válida — workspace possui registros ativos e deletados, apenas os ativos devem constar no PDF | Mix de ativos e deletados | PDF gerado apenas com registros ativos |
| Classe 3 | Inválida — workspace possui apenas registros com status deleted no período selecionado | Apenas registros deletados | Mensagem de ausência de dados, PDF não gerado |

### Casos de Teste

| Caso | Situação | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Apenas ativos | PDF com todos os ativos | Correto | P |
| 2 | Mix de ativos e deletados | PDF apenas com ativos | Deletados excluídos | P |
| 3 | Apenas deletados | Mensagem de ausência | Mensagem exibida | P |