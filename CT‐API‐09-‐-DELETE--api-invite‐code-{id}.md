## Modelagem: DELETE /api/invite-code/{id}

-Responsável: Maria Sabrina

**Técnica:** Particionamento de Equivalência

O endpoint exclui permanentemente um código de convite pelo seu `id`, recebido como parâmetro de rota. A rota tem restrição de tipo inteiro (`{id:int}`). As partições são definidas pela existência do código no banco de dados.

### Partições de Equivalência — id

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID existente | `id` de um convite presente no banco | 200 OK — convite excluído |
| P2 | ID inexistente | `id` inteiro não cadastrado no banco | 404 Not Found |

> Observação: por causa da restrição de rota `{id:int}`, um `id` não numérico (ex.: `abc`) não casa com a rota e resulta em 404 — não chega ao serviço.

### Casos de Teste

**CT-01 — Partição P1: ID existente**

Parâmetro de rota: `id` de um convite previamente criado (ex.: variável `inviteCodeId` definida no CT-API-08).

Resultado esperado: Convite excluído com sucesso — 200 OK.

---

**CT-02 — Partição P2: ID inexistente**

Parâmetro de rota: `id = 99999`

Resultado esperado: 404 Not Found — código de convite não encontrado.

---

## Documentação da API — Exclusão de Código de Convite

### Endpoint
`DELETE /api/invite-code/{id}`

### Descrição
Exclui permanentemente um código de convite pelo seu ID. Retorna 200 quando o convite existe e é removido; 404 quando não há convite com o ID informado.

### Requisição

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Parâmetros de Rota**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| id | int | Sim | ID do código de convite a ser excluído |

### Respostas

**200 — Código de convite excluído com sucesso**

Corpo vazio.

**404 — Código de convite não encontrado**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "traceId": "00-792a7bf3f922f59827c95571968c51a1-041a6fd868f27ae0-00"
}
```

---

## Implementação no Postman: DELETE /api/invite-code/{id}

### Pré-requisitos

- API rodando em `http://localhost:5281`
- Para o CT-01: um código de convite existente no banco (ex.: criado pelo CT-API-08, que define a variável `inviteCodeId`)
- Postman instalado

### Passo a passo

1. Na collection **Elo de Cuidado - Testes**, criar request **TC-01 - Excluir convite existente:**
   - Método: `DELETE`
   - URL: `{{baseUrl}}/api/invite-code/{{inviteCodeId}}`
   - Body: nenhum
   - Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
2. Criar request **TC-02 - Excluir convite inexistente:**
   - Método: `DELETE`
   - URL: `{{baseUrl}}/api/invite-code/99999`
   - Body: nenhum
   - Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo
3. Executar primeiro o CT-API-08 (POST) para popular `inviteCodeId` no environment
4. Executar o TC-01 e, em seguida, o TC-02

### Script - TC-01

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

### Script - TC-02

```javascript
pm.test("Status code deve ser 404 para ID inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

## Relatório de Execução de Testes — DELETE /api/invite-code/{id}

### Endpoint testado
`DELETE /api/invite-code/{id}`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman / Newman (CLI oficial do Postman) |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5281 |
| Banco de dados | SQLite com `Foreign Keys=False` — mesma configuração dos testes unitários do projeto, pois não havia MariaDB disponível |
| Correção aplicada para executar | Registro de `IInviteCodeService` na injeção de dependências (pendência do `Program.cs` da main — ver achados) |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Exclusão de convite existente**

Resultado esperado: 200 — Convite excluído com sucesso

Resultado obtido: 200 OK — o convite criado no CT-API-08 foi excluído com sucesso (corpo vazio)

Status: **Aprovado**
<img width="1280" height="800" alt="evidencia-CT-API-09-TC01-200" src="https://github.com/user-attachments/assets/bb03434a-1822-418f-94aa-c26d963d5037" />

---

**CT-02 — Exclusão de convite inexistente**

Resultado esperado: 404 — Convite não encontrado

Resultado obtido: 404 Not Found — `id = 99999` não existe no banco

Status: **Aprovado**

<img width="1280" height="800" alt="evidencia-CT-API-09-TC02-404" src="https://github.com/user-attachments/assets/ca44f04c-f21f-411d-b318-3c4137d4faf6" />


---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

### Achados de teste / Pendências conhecidas no código

> Observações da análise do código-fonte atual (`backend/`) que afetam a execução deste endpoint.

1. **`IInviteCodeService` não está registrado na injeção de dependências** (`Program.cs` registra apenas `IUserService`). O `InviteCodeController` depende de `IInviteCodeService`, então qualquer chamada — inclusive o DELETE — retorna **500** antes de executar a lógica. Correção: adicionar `builder.Services.AddScoped<IInviteCodeService, InviteCodeService>();`. Enquanto isso não for corrigido, o CT-01 e o CT-02 retornam 500 em vez de 200/404.
2. **Pré-condição do CT-01 depende de um convite existente.** Como o `POST /api/invite-code` também está bloqueado pelos defeitos descritos no CT-API-08 (DI e `WorkspaceId`/FK), criar um convite válido para excluir exige antes corrigir o POST ou inserir um registro diretamente no banco.
3. A restrição de rota `{id:int}` garante que IDs não inteiros não cheguem ao serviço (retornam 404 pela própria rota), o que torna desnecessário um caso de teste específico para tipo inválido.

### Conclusão

O endpoint `DELETE /api/invite-code/{id}` foi modelado por Particionamento de Equivalência sobre a existência do `id` (existente → 200; inexistente → 404) e executado contra os endpoints reais. **Ambos os casos passaram:** o CT-01 excluiu com 200 OK um convite previamente criado e o CT-02 retornou 404 para um `id` inexistente — comportamento coerente com `InviteCodeService.DeleteAsync` e com os testes unitários do projeto (`DeleteAsync_DeveInvalidarCodigoExistente` e `DeleteAsync_DeveRetornarFalse_QuandoCodigoNaoExistir`). A execução exigiu o registro de `IInviteCodeService` na injeção de dependências (pendência da main, sem a qual o controller retorna 500).
