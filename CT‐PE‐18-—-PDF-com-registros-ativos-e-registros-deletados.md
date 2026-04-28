**Responsável:** Maria Sabrina Pinho dos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-18 |
| Titulo | PDF com registros ativos e registros deletados |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T45 — PDF nao inclui registros excluidos |
| Requisito | R9 — HU-09 Gerar PDF |
| Modo de Falha | F42 — PDF com registros deletados |
| Responsavel | Maria Sabrina Pinho dos Santos |
| Estado | P — Pendente |

### Particoes de Equivalencia

| Classe | Tipo | Registros | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | Apenas registros ativos | PDF com todos os registros ativos |
| Classe 2 | Valida | Mix de ativos e deletados | PDF apenas com ativos |
| Classe 3 | Invalida | Apenas registros deletados | PDF nao gerado ou vazio |

### Casos de Teste

| Caso | Situacao | Resultado Esperado | Resultado Obtido | Estado |
|------|----------|--------------------|------------------|--------|
| 1 | Apenas ativos | PDF com todos os ativos | Correto | P |
| 2 | Mix de ativos e deletados | PDF apenas com ativos | Deletados excluidos | P |
| 3 | Apenas deletados | Mensagem de ausencia | Mensagem exibida | P |