# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint
`POST /api/users/create`

## Partições de Equivalência — Campo de Email

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Email inválido | Email em formato incorreto (sem @ ou domínio) | Erro de validação / Bad Request |
| P2 | Campos em branco | Email não preenchido | Erro de validação / Bad Request |
| P3 | Email válido | Email no formato correto e campos preenchidos | Usuário criado com sucesso (Status 200 OK) |

## Casos de teste

### CT01 — Partição P1: Email inválido
**Body da Requisição:**
```json
{
  "Name": "João Silva",
  "Email": "joaosilva.com",
  "Password": "senhaforte123"
}