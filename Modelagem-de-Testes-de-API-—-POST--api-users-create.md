<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Modelagem: POST /api/users/create</h3>
<p class="font-claude-response-body break-words whitespace-normal"><strong>Técnica:</strong> Particionamento de Equivalência</p>
<p class="font-claude-response-body break-words whitespace-normal">O endpoint recebe <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">name</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">email</code> e <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">password</code> (todos obrigatórios). As partições são definidas pela validade do formato do email.</p>
<div class="overflow-x-auto w-full px-2 mb-6">
ID | Partição | Tipo | Body | Status Esperado
-- | -- | -- | -- | --
TC-01 | Dados válidos | Válida | {"name": "Maria Teste", "email": "maria@email.com", "password": "Senha@123"} | 200 OK
TC-02 | Email inválido (sem @) | Inválida | {"name": "Maria Teste", "email": "emailinvalido", "password": "Senha@123"} | 400 Bad Request

</div>
<p class="font-claude-response-body break-words whitespace-normal"><strong>Evidências:</strong></p>
<p class="font-claude-response-body break-words whitespace-normal"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">[COLOQUE AQUI O PRINT DO TC-01 — PASSED]</code></p>
<p class="font-claude-response-body break-words whitespace-normal"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">[COLOQUE AQUI O PRINT DO TC-02 — FAILED]</code></p>
<p class="font-claude-response-body break-words whitespace-normal"><strong>Conclusão:</strong> O TC-02 revelou um bug no sistema — a API aceita emails em formato inválido sem retornar erro de validação.</p><!--EndFragment-->
</body>
</html>