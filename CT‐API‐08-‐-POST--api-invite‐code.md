## Modelagem: POST /api/invite-code

-Responsável: Maria Sabrina

**Técnica:** Particionamento de Equivalência

O endpoint gera um novo código de convite. No contrato atual, o corpo da requisição aceita apenas o campo opcional `expiresAt` (data de expiração). Quando `expiresAt` não é informado, o serviço aplica o padrão de **7 dias** a partir da criação. O próprio `code` de 8 caracteres é gerado pelo servidor. As partições são definidas pela validade da data de expiração informada.

### Partições de Equivalência — expiresAt

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Data válida ou ausente | `expiresAt` no futuro, ou omitido (assume o padrão de 7 dias) | 200 OK — convite criado |
| P2 | Data inválida | `expiresAt` no passado (convite nasceria expirado) | 400 Bad Request — data inválida |

### Casos de Teste

**CT-01 — Partição P1: data de expiração válida**

```json
{
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

Resultado esperado: Convite criado com sucesso — 200 OK, com `code` de 8 caracteres e `expiresAt` no futuro.

---

**CT-02 — Partição P2: data de expiração no passado**

```json
{
  "expiresAt": "2000-01-01T00:00:00Z"
}
```

Resultado esperado: 400 Bad Request — a data de expiração não deve estar no passado.

---

## Documentação da API — Geração de Código de Convite

### Endpoint
`POST /api/invite-code`

### Descrição
Gera um novo código de convite. O `code` (8 caracteres) é gerado pelo servidor. A data de expiração é opcional; se não informada, o convite expira em 7 dias a partir da criação.

### Requisição

**Headers**

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável.

**Body**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| expiresAt | datetime ISO 8601 | Não | Data de expiração do convite. Padrão: 7 dias a partir da criação |

```json
{
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

> O corpo pode ser enviado vazio (`{}`) — nesse caso o convite assume a expiração padrão de 7 dias.

### Respostas

**200 — Código de convite criado com sucesso**

```json
{
  "id": 1,
  "code": "A1B2C3D4",
  "expiresAt": "2027-01-01T00:00:00Z",
  "createdAt": "2026-06-18T10:00:00Z"
}
```

**400 — Corpo inválido (ex.: tipo de `expiresAt` incorreto)**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "request": ["The request field is required."]
  }
}
```

---

## Implementação no Postman: POST /api/invite-code

### Pré-requisitos

- API rodando em `http://localhost:5281`
- Banco de dados (MariaDB) inicializado e migrado
- Postman instalado

### Passo a passo

1. Abrir o Postman e criar um novo Environment chamado **Elo de Cuidado** (opcional)
2. Adicionar variável `baseUrl` com valor `http://localhost:5281`
3. Criar uma Collection chamada **Elo de Cuidado - Testes** (opcional)
4. Criar request **TC-01 - Criar convite com data válida:**
   - Método: `POST`
   - URL: `{{baseUrl}}/api/invite-code`
   - Aba **Body**: selecionar `raw` > `JSON`
   - Conteúdo do body:
```json
{
  "expiresAt": "2027-01-01T00:00:00Z"
}
```
   - Na aba **Scripts → Post-res**, inserir o script do TC-01 abaixo
5. Criar request **TC-02 - Data de expiração no passado:**
   - Método: `POST`
   - URL: `{{baseUrl}}/api/invite-code`
   - Aba **Body**: selecionar `raw` > `JSON`
   - Conteúdo do body:
```json
{
  "expiresAt": "2000-01-01T00:00:00Z"
}
```
   - Na aba **Scripts → Post-res**, inserir o script do TC-02 abaixo
6. Selecionar o environment **Elo de Cuidado** e executar as duas requests

### Script - TC-01

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém code de 8 caracteres", function () {
    let body = pm.response.json();
    pm.expect(body).to.have.property("code");
    pm.expect(body.code).to.have.lengthOf(8);
});

pm.test("expiresAt está no futuro", function () {
    let body = pm.response.json();
    let expires = new Date(body.expiresAt);
    pm.expect(expires.getTime()).to.be.greaterThan(Date.now());
});

// Guarda o id para reutilizar no teste de DELETE (CT-API-09)
pm.environment.set("inviteCodeId", pm.response.json().id);
```

### Script - TC-02

```javascript
pm.test("Status code deve ser 400 para data no passado", function () {
    pm.response.to.have.status(400);
});
```

---

## Relatório de Execução de Testes — POST /api/invite-code

### Endpoint testado
`POST /api/invite-code`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman / Newman (CLI oficial do Postman) |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5281 |
| Banco de dados | SQLite com `Foreign Keys=False` — mesma configuração dos testes unitários do projeto (`InviteCodeServiceTests`), pois não havia MariaDB disponível |
| Correção aplicada para executar | Registro de `IInviteCodeService` na injeção de dependências (pendência do `Program.cs` da main — ver achados) |
| Data de execução | 18/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Criação com data de expiração válida**

Resultado esperado: 200 — Convite criado com sucesso

Resultado obtido: 200 OK — convite criado com `code` de 8 caracteres (ex.: `W1WZZ7M2`); resposta com `id`, `code`, `expiresAt`, `createdAt`

Status: **Aprovado**

<img width="1280" height="800" alt="evidencia-CT-API-08-TC01-200" src="https://github.com/user-attachments/assets/7a94fef2-af5d-4fae-a3ac-f616da1936e5" />


---

**CT-02 — Data de expiração no passado**

Resultado esperado: 400 — Data inválida

Resultado obtido: 200 OK — o convite foi criado mesmo com `expiresAt` no passado (`2000-01-01`)

Status: **Reprovado** — o endpoint não valida a data de expiração (ver achados)

<img width="1280" height="800" alt="evidencia-CT-API-08-TC02-bug-200" src="https://github.com/user-attachments/assets/b3ecca08-4782-4ca9-a717-55756ea285fa" />


---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 1 | 1 |

### Achados de teste / Pendências conhecidas no código

> Estas observações resultam da análise do código-fonte (`backend/`) e foram confirmadas durante a execução. Devem ser registradas como defeitos.

1. **`IInviteCodeService` não está registrado na injeção de dependências.** Em `Program.cs` apenas `IUserService` é registrado (`AddScoped<IUserService, UserService>()`). O `InviteCodeController` depende de `IInviteCodeService`, então **qualquer** chamada ao endpoint lança `Unable to resolve service for type 'IInviteCodeService'` e retorna **500** antes de executar a lógica. **Confirmado:** foi necessário adicionar `builder.Services.AddScoped<IInviteCodeService, InviteCodeService>();` para que os testes pudessem rodar.
2. **`WorkspaceId` nunca é definido na criação.** `InviteCodeService.CreateAsync` cria o `InviteCode` sem atribuir `WorkspaceId` (fica `0`). O modelo exige `WorkspaceId` com chave estrangeira obrigatória para `Workspace`. Contra o MariaDB (com FK ativa), o `SaveChanges` viola a FK e o POST retorna **500**. Os testes unitários só passam porque executam com `PRAGMA foreign_keys = OFF`. O contrato precisa receber e atribuir o `workspaceId`.
3. **Documentação anterior desatualizada.** A página `InviteCode.md` descreve um corpo com `workspaceId` e uma resposta contendo `workspaceId` — campos que **não existem** no `CreateInviteCodeRequest` nem no `InviteCodeResponse` atuais. Esta página reflete o contrato vigente do código.
4. **Ausência de validação de `expiresAt`.** Não há checagem de data. **Confirmado no CT-02:** uma data no passado (`2000-01-01`) foi aceita e o convite criado com 200, quando o esperado seria 400.

### Conclusão

O endpoint `POST /api/invite-code` foi modelado por Particionamento de Equivalência a partir do contrato atual do código (corpo com `expiresAt` opcional, `code` gerado pelo servidor) e executado contra os endpoints reais. O CT-01 confirmou a criação do convite com 200 OK e `code` de 8 caracteres. O CT-02 revelou um defeito: à semelhança do bug de validação de e-mail já documentado no projeto (CT-API-01), o endpoint **não valida a data de expiração**, aceitando uma data no passado e retornando 200 em vez de 400. Para tornar a execução possível foi necessário registrar `IInviteCodeService` na injeção de dependências (pendência da main) e usar a configuração de banco dos testes unitários (SQLite com FK desabilitada); com o MariaDB e a FK ativa, o POST ainda falharia por não definir `WorkspaceId` (ver achados). Recomenda-se: registrar o serviço no DI, atribuir o `WorkspaceId` na criação e validar `expiresAt`.
