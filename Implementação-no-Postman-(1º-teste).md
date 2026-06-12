GET https://jsonplaceholder.typicode.com/todos/{{id}}
CT01 — ID inválido (id = abc)
javascriptpm.test("Status 404", function () {
    pm.response.to.have.status(404);
});
CT02 — ID inexistente (id = 9999)
javascriptpm.test("Status 404", function () {
    pm.response.to.have.status(404);
});
CT03 — ID válido (id = 1)
javascriptpm.test("Status 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Retorna tarefa correta", function () {
    var json = pm.response.json();
    pm.expect(json.id).to.eql(1);
});