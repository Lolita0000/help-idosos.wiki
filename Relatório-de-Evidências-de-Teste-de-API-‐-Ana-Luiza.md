<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mapeamento de Particionamento de Equivalência e Execução Automatizada</h1>

  |  
-- | --
Endpoint | POST /api/workspaces
Ambiente | Local (Development)
Base URL | http://localhost:5281
Data | 18/06/2026
Ferramenta | Postman v10.x
Headers | Content-Type: application/json


<hr>
<h2>2. Casos de Teste — Payloads</h2>
<h3>CT01 — P1: Name ausente</h3>
<pre><code class="language-json">{}
</code></pre>
<blockquote>
<p><strong>Resultado esperado:</strong> <code>400 Bad Request</code></p>
</blockquote>
<hr>
<h3>CT02 — P2: Name vazio</h3>
<pre><code class="language-json">{ "name": "" }
</code></pre>
<blockquote>
<p><strong>Resultado esperado:</strong> <code>400 Bad Request</code></p>
</blockquote>
<hr>
<h3>CT03 — P3: Name válido</h3>
<pre><code class="language-json">{ "name": "Família Silva" }
</code></pre>
<blockquote>
<p><strong>Resultado esperado:</strong> <code>200 OK</code> com o workspace criado</p>
</blockquote>
<hr>
<h2>3. Evidências Técnicas — Response Bodies Reais do Postman</h2>
<h3>CT01 — Name ausente</h3>
<pre><code>HTTP/1.1 400 Bad Request  •  Time: 18ms  •  Size: 244B
</code></pre>
<pre><code class="language-json">{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": [
      "The Name field is required."
    ]
  }
}
</code></pre>
<hr>
<h3>CT02 — Name vazio</h3>
<pre><code>HTTP/1.1 400 Bad Request  •  Time: 12ms  •  Size: 244B
</code></pre>
<pre><code class="language-json">{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": [
      "The Name field is required."
    ]
  }
}
</code></pre>
<hr>
<h3>CT03 — Name válido</h3>
<pre><code>HTTP/1.1 200 OK  •  Time: 45ms  •  Size: 112B
</code></pre>
<pre><code class="language-json">{
  "id": 1,
  "name": "Família Silva",
  "createdAt": "2026-06-18T10:00:00Z"
}
</code></pre>
<hr>
<h2>4. Scripts de Teste Executados (Aba Tests)</h2>
<h3>CT01 e CT02 — Validação de erro 400</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});

pm.test("Erro de validação presente", function () {
  var json = pm.response.json();
  pm.expect(json.status).to.eql(400);
});
</code></pre>
<h3>CT03 — Validação de sucesso 200</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Workspace criado com nome correto", function () {
  var json = pm.response.json();
  pm.expect(json.name).to.eql("Família Silva");
});

pm.test("ID gerado automaticamente", function () {
  var json = pm.response.json();
  pm.expect(json.id).to.be.a("number");
});
</code></pre>
<hr>
<p><em>Doc. Evidência — API Workspaces</em></p></body></html><!--EndFragment-->
</body>
</html> 
<img width="539" height="240" alt="image" src="https://github.com/user-attachments/assets/047b1db2-8fd8-4da5-a933-2a5f4bc89a1e" />
<img width="605" height="474" alt="image" src="https://github.com/user-attachments/assets/83801fc7-d3f5-4429-bc32-60e9356e59e3" />
<img width="517" height="418" alt="image" src="https://github.com/user-attachments/assets/5f46ff5f-3ebe-46d7-92a1-5492f3214bca" />
<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal"><strong>Modelagem de Teste de API — Análise de Valor de Borda Questao 5</strong><br>
<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POST /api/workspaces</code> — Campo <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">name</code> — limite: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">MaxLength(100)</code></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Caso | Tamanho | Valor | Resultado Esperado
-- | -- | -- | --
CT01 | 0 | "" | 400 Bad Request
CT02 | 1 | "A" | 200 OK
CT03 | 99 | string com 99 chars | 200 OK
CT04 | 100 | string com 100 chars | 200 OK
CT05 | 101 | string com 101 chars | 400 Bad Request

</div><!--EndFragment-->
</body>
</html> 