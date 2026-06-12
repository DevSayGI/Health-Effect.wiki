<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal"><strong>Técnica: Particionamento de Equivalência</strong><br>
<strong>Endpoint: GET /todos/{id}</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | ID inválido | ID não numérico ou negativo | 404 Not Found
P2 | ID inexistente | ID numérico maior que 200 | 404 Not Found
P3 | ID válido | ID entre 1 e 200 | 200 OK com a tarefa

</div>
<p class="font-claude-response-body break-words whitespace-normal"><strong>CT01 — P1: ID inválido</strong><br>
<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /todos/abc</code> → Esperado: 404</p>
<p class="font-claude-response-body break-words whitespace-normal"><strong>CT02 — P2: ID inexistente</strong><br>
<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /todos/9999</code> → Esperado: 404</p>
<p class="font-claude-response-body break-words whitespace-normal"><strong>CT03 — P3: ID válido</strong><br>
<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /todos/1</code> → Esperado: 200 com corpo JSON da tarefa</p><!--EndFragment-->
</body>
</html>