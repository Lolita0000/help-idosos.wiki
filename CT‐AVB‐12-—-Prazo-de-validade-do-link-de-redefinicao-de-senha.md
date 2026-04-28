**Responsável:** Jair Ramos Santos

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-12 |
| Titulo | Prazo de validade do link de redefinicao de senha |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF30 — Link de redefinicao de senha |
| Requisito | R10 — HU-10 Redefinir senha de membro |
| Modo de Falha | F30 — Link de redefinicao reutilizado |
| Responsavel | Jair Ramos Santos |
| Estado | P — Pendente |

### Objetivo
Verificar se o link de redefinicao de senha expira corretamente apos 1 hora conforme especificado.

### Valores de Borda

| Limite | Tempo | Resultado Esperado |
|--------|-------|-------------------|
| Antes da expiracao | 59 minutos e 59 segundos apos geracao | Link valido |
| No limite | 60 minutos exatos | Link invalido |
| Apos expiracao | 61 minutos | Link invalido |

### Casos de Teste

| Caso | Tempo | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|--------------------|------------------|--------|
| 1 | 59 min | Link aceito | A verificar | P |
| 2 | 60 min | Link expirado | A verificar | P |
| 3 | 61 min | Link expirado | A verificar | P |