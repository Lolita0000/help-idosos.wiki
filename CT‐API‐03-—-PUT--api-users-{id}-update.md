## Modelagem

**Responsável:** Ludmila Alves  
**Técnica:** Particionamento de Equivalência  

O endpoint atualiza os dados de um usuário existente. O ID informado deve existir no banco de dados e os campos enviados são opcionais.

### Partições de Equivalência — ID do Usuário

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | Usuário não cadastrado | 404 Not Found |
| P2 | ID válido | Usuário existente | 200 OK |

### Casos de Teste

| ID | Descrição | Esperado |
|----|-----------|----------|
| CT-01 | ID válido | 200 OK |
| CT-02 | ID inexistente | 404 Not Found |

---

## Documentação

**Endpoint:** `PUT /api/users/{id}/update`  
**Descrição:** Responsável por atualizar os dados de um usuário existente no sistema. Todos os campos enviados são opcionais.

### Headers

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

**Autenticação:** Não aplicável.

### Body

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| name | string | Não | Nome do usuário |
| email | string | Não | Email do usuário |
| password | string | Não | Senha do usuário |

```json
{
  "name": "Maria Atualizada"
}
```

### Respostas

**200 — Usuário atualizado com sucesso**
```json
{
  "id": 1,
  "name": "Maria Atualizada",
  "email": "maria@email.com"
}
```

**404 — Usuário não encontrado**
```
Not Found
```

---

## Implementação no Postman

**Pré-requisitos:**
- API rodando em `http://localhost:5281`
- Postman instalado
- Banco inicializado
- Usuário previamente cadastrado

### CT-01 — Atualização válida

**Método:** `PUT`  
**URL:** `{{baseUrl}}/api/users/1/update`

**Body:**
```json
{
  "name": "Maria Atualizada",
  "email": "maria.atualizada@email.com"
}
```

**Script:**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta contém nome atualizado", function () {
    const json = pm.response.json();
    pm.expect(json.name).to.eql("Maria Atualizada");
});

pm.test("Resposta contém email atualizado", function () {
    const json = pm.response.json();
    pm.expect(json.email).to.eql("maria.atualizada@email.com");
});
```

### CT-02 — Usuário inexistente

**Método:** `PUT`  
**URL:** `{{baseUrl}}/api/users/99999/update`

**Body:**
```json
{
  "name": "Maria Atualizada",
  "email": "maria.atualizada@email.com"
}
```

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
| CT-01 | Atualização válida | 200 | 200 | ✅ OK |
| CT-02 | Usuário inexistente | 404 | 404 | ✅ OK |

### Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

### Evidências

**CT-01 — Atualização válida (200 OK)**

<img width="1404" height="529" alt="test2-valido" src="https://github.com/user-attachments/assets/670ab83f-3314-4560-a311-5dcd3d4b12e7" />


**CT-02 — Usuário inexistente (404 Not Found)**

<img width="1403" height="316" alt="test2-invalido" src="https://github.com/user-attachments/assets/bbc1cf26-fd1d-4dcf-8712-e780cc3f8d82" />


**Conclusão:** Ambos os casos de teste foram executados com sucesso. O endpoint `PUT /api/users/{id}/update` retorna 200 ao atualizar um usuário existente e 404 ao tentar atualizar um usuário inexistente, conforme esperado.
