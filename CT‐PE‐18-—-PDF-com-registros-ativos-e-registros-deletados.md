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
| Classe 1 | Válida | Apenas registros ativos | PDF com todos os registros ativos |
| Classe 2 | Válida | Mix de ativos e deletados | PDF apenas com ativos |
| Classe 3 | Inválida | Apenas registros deletados | PDF não gerado ou vazio |

### Casos de Teste

| Caso | Situação | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Apenas ativos | PDF com todos os ativos | Correto | P |
| 2 | Mix de ativos e deletados | PDF apenas com ativos | Deletados excluídos | P |
| 3 | Apenas deletados | Mensagem de ausência | Mensagem exibida | P |