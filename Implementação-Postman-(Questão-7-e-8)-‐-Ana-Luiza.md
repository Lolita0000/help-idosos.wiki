<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold" data-sourcepos="1:1-1:51;0-50">Análise de Valor Limite — POST <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/api/workspaces</code></h1>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="3:1-8:43;52-251">
  |  
-- | --
Endpoint | POST /api/workspaces
Técnica | Análise de Valor Limite (Boundary Value Analysis)
Campo testado | name
Limite válido | 1 a 100 caracteres

</div><!--EndFragment-->
</body>
</html>

Questão 7 — Implementação Postman

Base URL: http://localhost:5281


CT01 — Name vazio (limite inferior inválido)

Payload

json{ "name": "" }

Script

javascriptpm.test("Status 400 para name vazio", function () {
    pm.response.to.have.status(400);
});


CT02 — Name com 1 caractere (limite inferior válido)

Payload

json{ "name": "A" }

Script

javascriptpm.test("Status 200 para name com 1 caractere", function () {
    pm.response.to.have.status(200);
});


CT03 — Name com 99 caracteres (abaixo do limite superior)

Payload

json{ "name": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }

Script

javascriptpm.test("Status 200 para name com 99 caracteres", function () {
    pm.response.to.have.status(200);
});
pm.test("Tamanho do nome correto", function () {
    var json = pm.response.json();
    pm.expect(json.name.length).to.eql(99);
});


CT04 — Name com 100 caracteres (limite superior válido)

Payload

json{ "name": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }

Script

javascriptpm.test("Status 200 para name com 100 caracteres", function () {
    pm.response.to.have.status(200);
});
pm.test("Tamanho do nome correto", function () {
    var json = pm.response.json();
    pm.expect(json.name.length).to.eql(100);
});


CT05 — Name com 101 caracteres (limite superior inválido)

Payload

json{ "name": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }

Script

javascriptpm.test("Status 400 para name com 101 caracteres", function () {
    pm.response.to.have.status(400);
}); 

<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="106:1-106:37;2089-2125">Questão 8 — Relatório de Execução</h2>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="108:1-114:38;2127-2327">
  |  
-- | --
Ferramenta | Postman
Ambiente | Local
Base URL | http://localhost:5281
Endpoint testado | POST /api/workspaces
Data de execução | 18/06/2026

</div><!--EndFragment-->
</body>
</html> 