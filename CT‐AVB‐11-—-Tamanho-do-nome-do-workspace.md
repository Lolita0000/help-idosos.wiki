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

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do mínimo | 0 caracteres | Campo obrigatório |
| Mínimo válido | 1 caractere | Workspace aceito |
| Máximo válido | 100 caracteres | Workspace aceito |
| Acima do máximo | 101 caracteres | Nome rejeitado |

### Casos de Teste

| Caso | Nome | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|------|---------|-------------------|------------------|--------|
| 1 | (vazio) | 0 | Campo obrigatório | A verificar | P |
| 2 | P | 1 | Workspace criado | A verificar | P |
| 3 | Nome com 100 chars | 100 | Workspace criado | A verificar | P |
| 4 | Nome com 101 chars | 101 | Nome rejeitado | A verificar | P |