## Modelagem

**Responsável:** Ludmila Alves  
**Técnica:** Particionamento de Equivalência  

O endpoint verifica a existência de um código de convite.

### Partições de Equivalência — ID do Convite

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | Convite não encontrado | 404 Not Found |
| P2 | ID válido | Convite encontrado | 200 OK |

### Casos de Teste

| ID | Descrição | Esperado |
|----|-----------|----------|
| CT-01 | ID válido | 200 OK |
| CT-02 | ID inexistente | 404 Not Found |

---

## Documentação

**Endpoint:** `GET /api/invite-code/{id}/valid`  
**Descrição:** Responsável por retornar um código de convite válido existente no sistema.

### Headers

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação:** Não aplicável.

### Parâmetros da URL

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| id | integer | Sim | Identificador do convite |

### Respostas

**200 — Convite encontrado**
```json
{
  "id": 1,
  "workspaceId": 1,
  "code": "ABC123",
  "createdAt": "2026-06-18T15:30:00Z"
}
```

**404 — Convite não encontrado**
```
Not Found
```

---

## Implementação no Postman

**Pré-requisitos:**
- API rodando em `http://localhost:5281`
- Postman instalado
- Banco inicializado
- Convite previamente cadastrado

### CT-01 — Convite válido

**Método:** `GET`  
**URL:** `{{baseUrl}}/api/invite-code/1/valid`

**Script:**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém propriedades do convite", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("id");
    pm.expect(json).to.have.property("code");
});
```

### CT-02 — Convite inexistente

**Método:** `GET`  
**URL:** `{{baseUrl}}/api/invite-code/99999/valid`

**Script:**
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
```

---

## Relatório de Execução

**Data de execução:** 18/06/2026  
**Ambiente:** Local — `http://localhost:5281`

| ID | Descrição | Esperado | Obtido | Status |
|----|-----------|----------|--------|--------|
| CT-01 | Convite válido | 200 | 200 | ✅ OK |
| CT-02 | Convite inexistente | 404 | 404 | ✅ OK |

### Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

### Evidências

**CT-01 — Convite válido (200 OK)**

![CT-01 válido](test1-valido.png)

**CT-02 — Convite inexistente (404 Not Found)**

![CT-02 inválido](test1-invalido.png)

**Conclusão:** Ambos os casos de teste foram executados com sucesso. O endpoint `GET /api/invite-code/{id}/valid` retorna 200 ao encontrar um convite existente e 404 ao buscar um convite inexistente, conforme esperado.
