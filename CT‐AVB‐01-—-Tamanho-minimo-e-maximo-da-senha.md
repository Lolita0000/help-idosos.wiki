**Responsável:** Pedro Antonio Aires Coelho

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-01 |
| Titulo | Tamanho minimo e maximo da senha |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Controle de Falha |
| Referencia | TF3 — Senha fraca no cadastro |
| Requisito | R2 — HU-02 Cadastrar e autenticar usuario |
| Modo de Falha | F3 — Senha fraca aceita |
| Responsavel | Pedro Antonio Aires Coelho |
| Estado | P — Pendente |

### Objetivo
Verificar o comportamento do sistema nos limites de tamanho de senha aceitos.

### Valores de Borda

| Limite | Valor | Resultado Esperado |
|--------|-------|-------------------|
| Abaixo do minimo | 7 caracteres | Sistema rejeita a senha |
| Minimo valido | 8 caracteres | Sistema aceita a senha |
| Acima do minimo | 9 caracteres | Sistema aceita a senha |

### Casos de Teste

| Caso | Senha | Tamanho | Resultado Esperado | Resultado Obtido | Estado |
|------|-------|---------|-------------------|------------------|--------|
| 1 | Senh@20 | 7 | Senha rejeitada | A verificar | P |
| 2 | Senh@202 | 8 | Senha aceita | A verificar | P |
| 3 | Senh@2026 | 9 | Senha aceita | A verificar | P |