<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal"><strong>Técnica: Análise de Valor Limite</strong><br>
<strong>Endpoint: GET /todos?userId={userId}</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Caso | Valor | Descrição | Resultado Esperado
-- | -- | -- | --
CT01 | userId = 0 | Abaixo do limite inferior | Lista vazia
CT02 | userId = 1 | Limite inferior válido | Lista com tarefas
CT03 | userId = 10 | Limite superior válido | Lista com tarefas
CT04 | userId = 11 | Acima do limite superior | Lista vazia

</div><!--EndFragment-->
</body>
</html>