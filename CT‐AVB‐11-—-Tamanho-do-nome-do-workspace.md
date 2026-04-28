**Responsável:** Jair Ramos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-11 |
| Titulo | Tamanho do nome do workspace |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T1 — Criar workspace com dados validos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho do nome do workspace.

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do minimo | 0 caracteres | Campo obrigatorio |
| Minimo valido | 1 caractere | Workspace aceito |
| Maximo valido | 100 caracteres | Workspace aceito |
| Acima do maximo | 101 caracteres | Nome rejeitado |

### Casos de Teste

| Caso | Nome | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | (vazio) | 0 | Campo obrigatorio | A verificar | P |
| 2 | P | 1 | Workspace criado | A verificar | P |
| 3 | Nome com 100 chars | 100 | Workspace criado | A verificar | P |
| 4 | Nome com 101 chars | 101 | Nome rejeitado | A verificar | P |