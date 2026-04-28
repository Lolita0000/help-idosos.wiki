**Responsável:** Leticia Rodrigues de Souza

| Campo | Descricao |
|-------|-----------|
| ID | CT-AVB-16 |
| Titulo | Tamanho e formato do codigo de convite |
| Tecnica | Analise de Valor de Borda |
| Tipo | Teste de Aceite |
| Referencia | T13 — Ingressar com convite invalido |
| Requisito | R3 — HU-03 Entrar por convite |
| Modo de Falha | F39 — Codigo de convite expirado aceito |
| Responsavel | Leticia Rodrigues de Souza |
| Estado | P — Pendente |

### Valores de Borda

| Limite | Tamanho | Resultado Esperado |
|--------|---------|-------------------|
| Abaixo do formato | 7 caracteres | Codigo rejeitado |
| Formato correto | 8 caracteres (ELC-XXXX) | Codigo aceito se valido |
| Acima do formato | 9 caracteres | Codigo rejeitado |

### Casos de Teste

| Caso | Codigo | Resultado Esperado | Resultado Obtido | Estado |
|------|--------|--------------------|------------------|--------|
| 1 | ELC-123 (7 chars) | Codigo rejeitado | A verificar | P |
| 2 | ELC-1234 (8 chars) | Verificado no banco | A verificar | P |
| 3 | ELC-12345 (9 chars) | Codigo rejeitado | A verificar | P |