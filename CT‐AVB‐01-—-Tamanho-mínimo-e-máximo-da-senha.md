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

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|-----------|--------------------|
| Inválida inferior | Senhas com menos de 8 caracteres | Sistema rejeita a senha |
| Válida | Senhas entre 8 e 16 caracteres | Sistema aceita a senha |
| Inválida superior | Senhas com mais de 16 caracteres | Sistema rejeita a senha |

### Valores de Borda

| Partição | Valor | Resultado Esperado |
|----------|-------|--------------------|
| Inválida inferior | 6 caracteres | Sistema rejeita a senha |
| Inválida inferior | 7 caracteres | Sistema rejeita a senha |
| Válida | 8 caracteres | Sistema aceita a senha |
| Válida | 16 caracteres | Sistema aceita a senha |
| Inválida superior | 17 caracteres | Sistema rejeita a senha |
| Inválida superior | 18 caracteres | Sistema rejeita a senha |

### Casos de Teste

| Caso | Senha | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|---------|-------------------|------------------|--------|
| 1 | Senh@6 | 6 | Senha rejeitada | A verificar | P |
| 2 | Senh@20 | 7 | Senha rejeitada | A verificar | P |
| 3 | Senh@202 | 8 | Senha aceita | A verificar | P |
| 4 | Senh@2026Abc123 | 16 | Senha aceita | A verificar | P |
| 5 | Senh@2026Abc1234 | 17 | Senha rejeitada | A verificar | P |
| 6 | Senh@2026Abc12345 | 18 | Senha rejeitada | A verificar | P |