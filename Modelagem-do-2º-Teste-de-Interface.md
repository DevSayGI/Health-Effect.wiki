<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal"><strong>Técnica: Particionamento de Equivalência</strong><br>
<strong>Tela: Filtro de tarefas por status</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Índice | Partição | Valor | Resultado Esperado
-- | -- | -- | --
P1 | Campo vazio | (vazio) | Exibe todas as tarefas
P2 | Status pendente | pendente | Exibe apenas tarefas pendentes
P3 | Status concluída | concluída | Exibe apenas tarefas concluídas

</div>
<p class="font-claude-response-body break-words whitespace-normal"><strong>CT01 — Filtro vazio</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Filtro: (vazio)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Esperado: Todas as tarefas exibidas</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal"><strong>CT02 — Filtro pendente</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Filtro: pendente</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Esperado: Apenas tarefas pendentes</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal"><strong>CT03 — Filtro concluída</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Filtro: concluída</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Esperado: Apenas tarefas concluídas</li>
</ul>
<!--EndFragment-->
</body>
</html>