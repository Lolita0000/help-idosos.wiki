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

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiração | 59 minutos e 59 segundos após geração | Link válido |
| No limite | 60 minutos exatos | Link inválido |
| Após expiração | 61 minutos | Link inválido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 59 min | Link aceito | A verificar | P |
| 2 | 60 min | Link expirado | A verificar | P |
| 3 | 61 min | Link expirado | A verificar | P |