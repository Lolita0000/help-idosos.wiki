**Responsável:** Jair Ramos Santos

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-12 |
| Título | Prazo de validade do link de redefinição de senha |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF30 — Link de redefinição de senha |
| Requisito | R10 — HU-10 Redefinir senha de membro |
| Modo de Falha | F30 — Link de redefinição reutilizado |
| Responsável | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar se o link de redefinição de senha expira corretamente após 1 hora conforme especificado. 

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Válida | Link utilizado em menos de 60 minutos após a geração | Sistema aceita o link e permite redefinição da senha |
| Inválida superior | Link utilizado com 60 minutos ou mais após a geração | Sistema rejeita o link como expirado |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Válida | 59min após geração | Link válido |
| Válida | 60min exatos após geração | Link expirado |
| Inválida superior | 61min após geração | Link expirado |
| Inválida superior | 62min após geração | Link expirado |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 59min | Link aceito | A verificar | P |
| 2 | 60min | Link expirado | A verificar | P |
| 3 | 61min | Link expirado | A verificar | P |
| 4 | 62min | Link expirado | A verificar | P |