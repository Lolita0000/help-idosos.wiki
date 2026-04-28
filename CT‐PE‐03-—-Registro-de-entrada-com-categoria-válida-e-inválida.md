**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descrição |
|-------|-----------|
| ID | CT-PE-03 |
| Título | Registro de entrada com categoria válida e inválida |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Referência | T19 — Registro com categoria selecionada |
| Requisito | R4 — HU-04 Registrar entrada no diário |
| Modo de Falha | F7 — Categoria de entrada inválida |
| Responsável | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema aceita apenas categorias válidas predefinidas e rejeita valores fora do conjunto permitido.

### Partições de Equivalência

| Classe | Tipo | Categoria | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Válida | Medicação | Entrada salva com categoria Medicação |
| Classe 2 | Válida | Consulta | Entrada salva com categoria Consulta |
| Classe 3 | Inválida | CategoriaInvalida | Sistema rejeita e retorna HTTP 400 |
| Classe 4 | Inválida | (em branco) | Campo obrigatório destacado |

### Casos de Teste

| Caso | Categoria | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | Medicação | Entrada salva corretamente | Entrada salva e exibida | P |
| 2 | Consulta | Entrada salva corretamente | Entrada salva e exibida | P |
| 3 | CategoriaInvalida | HTTP 400 retornado | HTTP 400 retornado | P |
| 4 | (em branco) | Mensagem de campo obrigatório | Mensagem exibida | P |