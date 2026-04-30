**Responsável:** Pedro Antônio Aires Coelho

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-01 |
| Título | Tamanho mínimo e máximo da senha |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referência | TF3 — Senha fraca no cadastro |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuário |
| Modo de Falha | F3 — Senha fraca aceita |
| Responsável | Pedro Antônio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho de senha aceitos. 

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do mínimo | 7 caracteres | Sistema rejeita a senha |
| Mínimo válido | 8 caracteres | Sistema aceita a senha |
| Acima do mínimo | 9 caracteres | Sistema aceita a senha |

### Casos de Teste

| Caso | Senha | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|---------|-------------------|------------------|--------|
| 1 | Senh@20 | 7 | Senha rejeitada | A verificar | P |
| 2 | Senh@202 | 8 | Senha aceita | A verificar | P |
| 3 | Senh@2026 | 9 | Senha aceita | A verificar | P |