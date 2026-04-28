**Responsável:** Letícia Rodrigues de Souza

| Campo | Descrição |
|-------|-----------|
| ID | CT-AVB-16 |
| Título | Tamanho e formato do código de convite |
| Técnica | Análise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referência | T13 — Ingressar com convite inválido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Código de convite expirado aceito |
| Responsável | Letícia Rodrigues de Souza |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do formato | 7 caracteres | Código rejeitado |
| Formato correto | 8 caracteres (ELC-XXXX) | Código aceito se válido |
| Acima do formato | 9 caracteres | Código rejeitado |

### Casos de Teste

| Caso | Código | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | ELC-123 (7 chars) | Código rejeitado | A verificar | P |
| 2 | ELC-1234 (8 chars) | Verificado no banco | A verificar | P |
| 3 | ELC-12345 (9 chars) | Código rejeitado | A verificar | P |