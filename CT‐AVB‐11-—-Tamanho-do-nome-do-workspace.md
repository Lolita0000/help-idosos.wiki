**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-11 |
| Título | Tamanho do nome do workspace |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T1 — Criar workspace com dados válidos |
| Requisito | R1 — HU-01 Criar workspace |
| Modo de Falha | F26 — Workspace sem sujeito acompanhado |
| Responsável | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho do nome do workspace. 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Nome vazio (0 caracteres) | Sistema rejeita, campo obrigatório |
| Válida | Nome entre 1 e 100 caracteres | Sistema aceita e cria o workspace |
| Inválida superior | Nome com mais de 100 caracteres | Sistema rejeita o nome |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 0 caracteres | Campo obrigatório |
| Válida | 1 caractere | Workspace criado |
| Válida | 100 caracteres | Workspace criado |
| Inválida superior | 101 caracteres | Nome rejeitado |
| Inválida superior | 102 caracteres | Nome rejeitado |

### Casos de Teste

| Caso | Nome | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | (vazio) | 0 | Campo obrigatório | A verificar | P |
| 2 | P | 1 | Workspace criado | A verificar | P |
| 3 | Nome com 100 chars | 100 | Workspace criado | A verificar | P |
| 4 | Nome com 101 chars | 101 | Nome rejeitado | A verificar | P |
| 5 | Nome com 102 chars | 102 | Nome rejeitado | A verificar | P |