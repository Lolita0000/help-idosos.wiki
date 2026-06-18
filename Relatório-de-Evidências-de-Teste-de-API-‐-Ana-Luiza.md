Mapeamento de Particionamento de Equivalência e Execução Automatizada

Endpoint: POST /api/workspaces Ambiente: Local (Development)
Base URL: http://localhost:5281 Data: 18/06/2026
Ferramenta: Postman v10.x Headers: Content-Type: application/

json

1. Resumo da Execução dos Casos de Teste
ID Caso de Teste Resultado
Esperado

Resultado Obtido Status

CT01 Name ausente / nulo 400 Bad Request 400 Bad Request Aprovado
CT02 Name enviado vazio ("") 400 Bad Request 400 Bad Request Aprovado
CT03 Name válido ("Família Silva") 200 OK 200 OK Aprovado

2. Evidências Técnicas (Response Bodies Reais do Postman)
CT01 — Name ausente
HTTP/1.1 400 Bad Request • Time: 18ms • Size: 244B
{
"type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
"title": "One or more validation errors occurred.",
"status": 400,
"errors": {
"Name": [
"The Name field is required."
]
}
}

CT02 — Name vazio

Doc. Evidência — API Workspaces Página 1 de 3

HTTP/1.1 400 Bad Request • Time: 12ms • Size: 244B
{
"type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
"title": "One or more validation errors occurred.",
"status": 400,
"errors": {
"Name": [
"The Name field is required."
]
}
}

CT03 — Name válido
HTTP/1.1 200 OK • Time: 45ms • Size: 112B
{
"id": 1,
"name": "Família Silva",
"createdAt": "2026-06-18T10:00:00Z"
}

3. Scripts de Teste Executados (Aba Tests)
Aba Tests — Validações Globais Aplicadas

Doc. Evidência — API Workspaces Página 2 de 3

// Script para CT01 e CT02
pm.test("Status code deve ser 400", function () {
pm.response.to.have.status(400);
});
pm.test("Erro de validação presente", function () {
var json = pm.response.json();
pm.expect(json.status).to.eql(400);
});
// Script para CT03
pm.test("Status code deve ser 200", function () {
pm.response.to.have.status(200);
});
pm.test("Workspace criado com nome correto", function () {
var json = pm.response.json();
pm.expect(json.name).to.eql("Família Silva");
});
pm.test("ID gerado automaticamente", function () {
var json = pm.response.json();
pm.expect(json.id).to.be.a("number");