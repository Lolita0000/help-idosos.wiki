**Responsável:** Gabriel Eduardo Barbosa da Silva

| Campo | Descricao |
|-------|-----------|
| ID | CT-PE-03 |
| Titulo | Registro de entrada com categoria valida e invalida |
| Tecnica | Particao de Equivalencia |
| Tipo | Teste de Aceite |
| Referencia | T19 — Registro com categoria selecionada |
| Requisito | R4 — HU-04 Registrar entrada no diario |
| Modo de Falha | F7 — Categoria de entrada invalida |
| Responsavel | Gabriel Eduardo Barbosa da Silva |
| Estado | P — Pendente |

### Objetivo
Verificar se o sistema aceita apenas categorias validas predefinidas e rejeita valores fora do conjunto permitido.

### Particoes de Equivalencia

| Classe | Tipo | Categoria | Resultado Esperado |
|--------|------|-----------|-------------------|
| Classe 1 | Valida | Medicacao | Entrada salva com categoria Medicacao |
| Classe 2 | Valida | Consulta | Entrada salva com categoria Consulta |
| Classe 3 | Invalida | CategoriaInvalida | Sistema rejeita e retorna HTTP 400 |
| Classe 4 | Invalida | (em branco) | Campo obrigatorio destacado |

### Casos de Teste

| Caso | Categoria | Resultado Esperado | Resultado Obtido | Estado |
|------|-----------|-------------------|------------------|--------|
| 1 | Medicacao | Entrada salva corretamente | Entrada salva e exibida | P |
| 2 | Consulta | Entrada salva corretamente | Entrada salva e exibida | P |
| 3 | CategoriaInvalida | HTTP 400 retornado | HTTP 400 retornado | P |
| 4 | (em branco) | Mensagem de campo obrigatorio | Mensagem exibida | P |