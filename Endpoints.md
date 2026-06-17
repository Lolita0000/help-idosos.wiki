📚 Documentação da API: Workspaces
==================================

Visão Geral
-----------

Endpoints para gerenciamento do ciclo de vida das áreas de trabalho (**Workspaces**).

### Base URL

    http://localhost:5000/api/workspaces
    

### Content-Type Padrão

    Content-Type: application/json
    

* * *

1\. Criar Workspace
===================

Cria um novo workspace no sistema.

### Endpoint

    POST /
    

### Corpo da Requisição (Body)

    {
      "name": "string"
    }
    

### Respostas

#### 200 OK

Workspace criado com sucesso.

    {
      "id": 1,
      "name": "Workspace do Charlinho",
      "createdAt": "2026-06-16T10:00:00Z",
      "updatedAt": null
    }
    

#### 400 Bad Request

Falha de validação (ex.: nome em branco).

* * *

2\. Buscar Workspace por ID
===========================

Retorna os detalhes de um workspace específico.

### Endpoint

    GET /{id}
    

### Parâmetros de Rota

| Parâmetro    | Tipo                                        | Descrição
|---------|--------|-----------------------------------------------|
| id  | int      | Identificador único do workspace

### Respostas

#### 204 No Content

Workspace excluído com sucesso.

> Não retorna corpo na resposta.

#### 404 Not Found

Workspace não encontrado.