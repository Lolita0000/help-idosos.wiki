POST http://localhost:5281/api/workspaces

CT01 — Name vazio (limite inferior)
json{ "name": "" }
javascriptpm.test("Status 400 para name vazio", function () {
    pm.response.to.have.status(400);
});
CT02 — Name com 1 caractere
json{ "name": "A" }
javascriptpm.test("Status 200 para name com 1 caractere", function () {
    pm.response.to.have.status(200);
});
CT03 — Name com 99 caracteres
json{ "name": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }
javascriptpm.test("Status 200 para name com 99 caracteres", function () {
    pm.response.to.have.status(200);
});
pm.test("Tamanho do nome correto", function () {
    var json = pm.response.json();
    pm.expect(json.name.length).to.eql(99);
});
CT04 — Name com 100 caracteres
json{ "name": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }
javascriptpm.test("Status 200 para name com 100 caracteres", function () {
    pm.response.to.have.status(200);
});
pm.test("Tamanho do nome correto", function () {
    var json = pm.response.json();
    pm.expect(json.name.length).to.eql(100);
});
CT05 — Name com 101 caracteres
json{ "name": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" }
javascriptpm.test("Status 400 para name com 101 caracteres", function () {
    pm.response.to.have.status(400);
});