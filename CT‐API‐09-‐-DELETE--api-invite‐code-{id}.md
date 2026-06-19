<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem: DELETE /api/invite-code/{id}</h1><p>-Responsável: Maria Sabrina</p><p><strong>Técnica:</strong> Particionamento de Equivalência</p><p>O endpoint recebe o identificador (<code inline="">id</code>) de um código de convite e realiza a exclusão do registro correspondente no sistema. As partições foram definidas considerando a existência do código de convite informado.</p><h3>Partições de Equivalência — ID do Código de Convite</h3>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | ID válido | ID corresponde a um código de convite existente no sistema | 200 OK / 204 No Content
P2 | ID inexistente | ID informado não possui registro correspondente | 404 Not Found

<hr><h1>Evidências</h1><h2>Teste válido:</h2><p><img width="221" height="232" alt="image" src="https://github.com/user-attachments/assets/d4ca8e83-73a9-4f15-8762-7062a3ba5b88" />]</p><hr><h2>Teste inválido:</h2><p>
<img width="218" height="232" alt="image" src="https://github.com/user-attachments/assets/4e975d52-8a17-42c8-8a2c-0a246d516e46" />
</p><hr><h1>Conclusão</h1><p>Os testes realizados utilizando o Postman no endpoint <code inline="">DELETE /api/invite-code/{id}</code> tiveram como objetivo validar o comportamento da API durante a exclusão de códigos de convite.</p><p>O CT-01 verifica se o sistema permite remover corretamente um código de convite existente, retornando sucesso quando o identificador informado é válido.</p><p>O CT-02 valida o tratamento de erros quando um identificador inexistente é enviado, garantindo que a API retorne uma resposta adequada ao usuário.</p><p>Após a execução dos testes, os resultados devem ser analisados para verificar se o comportamento do endpoint está de acordo com os requisitos esperados.</p></body></html><!--EndFragment-->
</body>
</html># Modelagem: DELETE /api/invite-code/{id}

-Responsável: Maria Sabrina

**Técnica:** Particionamento de Equivalência

O endpoint recebe o identificador (`id`) de um código de convite e realiza a exclusão do registro correspondente no sistema. As partições foram definidas considerando a existência do código de convite informado.

### Partições de Equivalência — ID do Código de Convite

| Índice | Partição       | Descrição                                                  | Resultado Esperado      |
| ------ | -------------- | ---------------------------------------------------------- | ----------------------- |
| P1     | ID válido      | ID corresponde a um código de convite existente no sistema | 200 OK / 204 No Content |
| P2     | ID inexistente | ID informado não possui registro correspondente            | 404 Not Found           |

---

# Casos de Teste

## **CT-01 — Partição P1: Exclusão de código de convite existente**

Endpoint:

```
DELETE /api/invite-code/1
```

Resultado esperado:

Código de convite removido com sucesso — 200 OK / 204 No Content

---

## **CT-02 — Partição P2: Exclusão de código de convite inexistente**

Endpoint:

```
DELETE /api/invite-code/99999
```

Resultado esperado:

404 Not Found — Código de convite não encontrado

---

# Documentação da API — Exclusão de Código de Convite

## Endpoint

`DELETE /api/invite-code/{id}`

## Descrição

Responsável pela exclusão de um código de convite existente no sistema através do seu identificador único.

---

# Requisição

## Headers

| Chave        | Valor            |
| ------------ | ---------------- |
| Content-Type | application/json |

---

## Autenticação

Não aplicável.

---

## Parâmetros da URL

| Campo | Tipo    | Obrigatório | Descrição                                            |
| ----- | ------- | ----------- | ---------------------------------------------------- |
| id    | integer | Sim         | Identificador do código de convite que será removido |

Exemplo:

```
DELETE /api/invite-code/1
```

---

# Respostas

## **200/204 — Código removido com sucesso**

```json
{
  "message": "Código de convite removido com sucesso."
}
```

---

## **404 — Código não encontrado**

```json
{
  "status": 404,
  "message": "Código de convite não encontrado."
}
```

---

# Implementação no Postman: DELETE /api/invite-code/{id}

## Pré-requisitos

* API rodando em `http://localhost:5281`
* Postman instalado
* Código de convite existente para teste

---

# Passo a passo

## 1. Criar request CT-01 — Excluir código válido

Método:

```
DELETE
```

URL:

```
{{baseUrl}}/api/invite-code/1
```

Body:

Não possui body.

Executar clicando em:

```
Send
```

---

## 2. Criar request CT-02 — Excluir código inexistente

Método:

```
DELETE
```

URL:

```
{{baseUrl}}/api/invite-code/99999
```

Body:

Não possui body.

Executar clicando em:

```
Send
```

---

# Scripts Postman

## Script — CT-01

```javascript
pm.test("Status code deve ser 200 ou 204", function () {
    pm.expect(pm.response.code).to.be.oneOf([200,204]);
});

pm.test("Resposta confirma exclusão do convite", function () {
    let body = pm.response.text();

    pm.expect(body).to.not.be.empty;
});
```

---

## Script — CT-02

```javascript
pm.test("Status code deve ser 404 para ID inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

# Relatório de Execução de Testes — DELETE /api/invite-code/{id}

## Endpoint testado

```
DELETE /api/invite-code/{id}
```

---

# Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:5281/ |
| Data de execução | 18/06/2026            |

---

# Casos de Teste e Evidências

## **CT-01 — Exclusão com ID válido**

Resultado esperado:

200 OK / 204 No Content — Código removido com sucesso

Resultado obtido:

[Preencher após execução]

Status:

Aprovado / Reprovado



---

## **CT-02 — Exclusão com ID inexistente**

Resultado esperado:

404 Not Found — Código não encontrado

Resultado obtido:

[Preencher após execução]

Status:

Aprovado / Reprovado


---

# Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | -         | -          |

---

# Evidências

## Teste válido:
<img width="221" height="232" alt="image" src="https://github.com/user-attachments/assets/d4ca8e83-73a9-4f15-8762-7062a3ba5b88" />]

---

## Teste inválido:

<img width="218" height="232" alt="image" src="https://github.com/user-attachments/assets/4e975d52-8a17-42c8-8a2c-0a246d516e46" />

---

# Conclusão

Os testes realizados utilizando o Postman no endpoint `DELETE /api/invite-code/{id}` tiveram como objetivo validar o comportamento da API durante a exclusão de códigos de convite.

O CT-01 verifica se o sistema permite remover corretamente um código de convite existente, retornando sucesso quando o identificador informado é válido.

O CT-02 valida o tratamento de erros quando um identificador inexistente é enviado, garantindo que a API retorne uma resposta adequada ao usuário.

Após a execução dos testes, os resultados devem ser analisados para verificar se o comportamento do endpoint está de acordo com os requisitos esperados.