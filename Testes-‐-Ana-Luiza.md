<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="9:1-9:45;97-141">Questão 9 — Modelagem: Tabela de Decisão</h3>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="11:1-11:19;143-161"><strong>Tela:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/login</code></p>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="13:1-18:102;163-476">
Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Email preenchido | S | N | S | S
R2 — Email em formato válido | S | S | N | S
R3 — Senha preenchida | S | S | S | N
Resultado esperado | Login realizado | Email obrigatório | Email inválido | Senha obrigatória

</div>

<blockquote class="ml-2 border-l-4 border-[hsl(var(--border-300)/0.1)] pl-4 text-text-300" data-sourcepos="56:1-56:79;1232-1310">
<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="56:3-56:79;1234-1310"><strong>Resultado esperado:</strong> Campo de senha marcado como inválido pelo navegador.</p></blockquote><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="60:1-60:47;1317-1363">Questão 10 — Implementação Robot Framework</h3>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="62:1-62:27;1365-1391"><strong>Arquivo:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">login.robot</code></p>

<div role="group" aria-label="Código robot" tabindex="0" data-sourcepos="64:1-136:4;1393-3733" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar para a área de transferência" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">robot</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-robot" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token settings section section-header" style="color: rgb(204, 123, 244);">*** Settings ***</span><span class="token token settings section">
</span></span><span><span class="token token settings section"></span><span class="token token settings section" style="color: rgb(244, 123, 133);">Library</span><span class="token token settings section">           SeleniumLibrary
</span></span><span><span class="token token settings section"></span><span class="token token settings section" style="color: rgb(244, 123, 133);">Suite Setup</span><span class="token token settings section">       Abrir navegador na tela de login
</span></span><span><span class="token token settings section"></span><span class="token token settings section" style="color: rgb(244, 123, 133);">Suite Teardown</span><span class="token token settings section">    Fechar navegador
</span></span><span><span class="token token settings section"></span><span>
</span></span><span><span></span><span class="token token variables section section-header" style="color: rgb(204, 123, 244);">*** Variables ***</span><span class="token token variables section">
</span></span><span><span class="token token variables section"></span><span class="token token variables section" style="color: rgb(211, 215, 222);">${</span><span class="token token variables section" style="color: rgb(251, 173, 96);">URL</span><span class="token token variables section" style="color: rgb(211, 215, 222);">}</span><span class="token token variables section">            http://localhost:5173/login
</span></span><span><span class="token token variables section"></span><span class="token token variables section" style="color: rgb(211, 215, 222);">${</span><span class="token token variables section" style="color: rgb(251, 173, 96);">BROWSER</span><span class="token token variables section" style="color: rgb(211, 215, 222);">}</span><span class="token token variables section">        chrome
</span></span><span><span class="token token variables section"></span><span class="token token variables section" style="color: rgb(211, 215, 222);">${</span><span class="token token variables section" style="color: rgb(251, 173, 96);">INPUT_EMAIL</span><span class="token token variables section" style="color: rgb(211, 215, 222);">}</span><span class="token token variables section">    xpath=//input[@type='email']
</span></span><span><span class="token token variables section"></span><span class="token token variables section" style="color: rgb(211, 215, 222);">${</span><span class="token token variables section" style="color: rgb(251, 173, 96);">INPUT_SENHA</span><span class="token token variables section" style="color: rgb(211, 215, 222);">}</span><span class="token token variables section">    xpath=//input[@type='password']
</span></span><span><span class="token token variables section"></span><span class="token token variables section" style="color: rgb(211, 215, 222);">${</span><span class="token token variables section" style="color: rgb(251, 173, 96);">BOTAO_ENTRAR</span><span class="token token variables section" style="color: rgb(211, 215, 222);">}</span><span class="token token variables section">   xpath=//button[normalize-space()='Entrar']
</span></span><span><span class="token token variables section"></span><span>
</span></span><span><span></span><span class="token token test-cases section section-header" style="color: rgb(204, 123, 244);">*** Test Cases ***</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section"></span><span class="token token test-cases section test-name" style="color: rgb(112, 184, 255);">CT01 - Login com dados válidos</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Dado que o usuário preenche o email</span><span class="token token test-cases section">    usuario@email.com
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">E preenche a senha</span><span class="token token test-cases section">                     12345678
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Quando clicar no botão Entrar</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Então a URL deve mudar do login</span><span class="token token test-cases section">
</span></span><span>
</span><span><span class="token token test-cases section"></span><span class="token token test-cases section test-name" style="color: rgb(112, 184, 255);">CT02 - Email não preenchido</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Dado que o usuário preenche o email</span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(211, 215, 222);">${</span><span class="token token test-cases section" style="color: rgb(251, 173, 96);">EMPTY</span><span class="token token test-cases section" style="color: rgb(211, 215, 222);">}</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">E preenche a senha</span><span class="token token test-cases section">                     12345678
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Quando clicar no botão Entrar</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Então o campo email deve ser inválido</span><span class="token token test-cases section">
</span></span><span>
</span><span><span class="token token test-cases section"></span><span class="token token test-cases section test-name" style="color: rgb(112, 184, 255);">CT03 - Email em formato inválido</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Dado que o usuário preenche o email</span><span class="token token test-cases section">    usuarioemail.com
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">E preenche a senha</span><span class="token token test-cases section">                     12345678
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Quando clicar no botão Entrar</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Então o campo email deve ser inválido</span><span class="token token test-cases section">
</span></span><span>
</span><span><span class="token token test-cases section"></span><span class="token token test-cases section test-name" style="color: rgb(112, 184, 255);">CT04 - Senha não preenchida</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Dado que o usuário preenche o email</span><span class="token token test-cases section">    usuario@email.com
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">E preenche a senha</span><span class="token token test-cases section">                     </span><span class="token token test-cases section" style="color: rgb(211, 215, 222);">${</span><span class="token token test-cases section" style="color: rgb(251, 173, 96);">EMPTY</span><span class="token token test-cases section" style="color: rgb(211, 215, 222);">}</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Quando clicar no botão Entrar</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section">    </span><span class="token token test-cases section" style="color: rgb(244, 123, 133);">Então o campo senha deve ser inválido</span><span class="token token test-cases section">
</span></span><span><span class="token token test-cases section"></span><span>
</span></span><span><span></span><span class="token token keywords section section-header" style="color: rgb(204, 123, 244);">*** Keywords ***</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Abrir navegador na tela de login</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Open Browser</span><span class="token token keywords section">              </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">URL</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">BROWSER</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Maximize Browser Window</span><span class="token token keywords section">
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Dado que o usuário preenche o email</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">[</span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Arguments</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">]</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">email</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Clear Element Text</span><span class="token token keywords section">        </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">INPUT_EMAIL</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Input Text</span><span class="token token keywords section">                </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">INPUT_EMAIL</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">email</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">E preenche a senha</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">[</span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Arguments</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">]</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">senha</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Clear Element Text</span><span class="token token keywords section">        </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">INPUT_SENHA</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Input Text</span><span class="token token keywords section">                </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">INPUT_SENHA</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">senha</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Quando clicar no botão Entrar</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Click Button</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">BOTAO_ENTRAR</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Então a URL deve mudar do login</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Sleep</span><span class="token token keywords section">                         1s
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Location Should Not Contain</span><span class="token token keywords section">   /login
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Então o campo email deve ser inválido</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(251, 173, 96);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">valid</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">}</span><span class="token token keywords section" style="color: rgb(244, 123, 133);">=</span><span class="token token keywords section">    Execute Javascript
</span></span><span>    ...    return document.querySelector("input[type='email']").validity.valid
</span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Should Be Equal</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">valid</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">False</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Então o campo senha deve ser inválido</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(251, 173, 96);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">valid</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">}</span><span class="token token keywords section" style="color: rgb(244, 123, 133);">=</span><span class="token token keywords section">    Execute Javascript
</span></span><span>    ...    return document.querySelector("input[type='password']").validity.valid
</span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Should Be Equal</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">valid</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(211, 215, 222);">${</span><span class="token token keywords section" style="color: rgb(251, 173, 96);">False</span><span class="token token keywords section" style="color: rgb(211, 215, 222);">}</span><span class="token token keywords section">
</span></span><span>
</span><span><span class="token token keywords section"></span><span class="token token keywords section keyword-name" style="color: rgb(112, 184, 255);">Fechar navegador</span><span class="token token keywords section">
</span></span><span><span class="token token keywords section">    </span><span class="token token keywords section" style="color: rgb(244, 123, 133);">Close Browser</span></span></code></pre></div></div>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="140:1-140:39;3740-3778">Questão 11 — Relatório de Execução</h3>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="142:1-148:38;3780-3991">
  |  
-- | --
Ferramenta | Robot Framework + SeleniumLibrary
Navegador | Google Chrome
Ambiente | Local
URL | http://localhost:5173/login
Data de execução | 18/06/2026

</div>

<blockquote class="ml-2 border-l-4 border-[hsl(var(--border-300)/0.1)] pl-4 text-text-300" data-sourcepos="189:1-189:78;5043-5120">
<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="189:3-189:78;5045-5120"><strong>Resultado esperado:</strong> Tela de confirmação com mensagem "E-mail enviado!".</p></blockquote><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="191:1-191:30;5122-5151"><strong>CT03 — Tentar outro email</strong></p>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="193:1-195:43;5153-5231">
Campo | Valor
-- | --
Ação | Clicar em "Tentar outro e-mail"

</div><!--EndFragment-->
</body>
</html> 
<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="163:1-163:60;4337-4396">Questão 12 — Modelagem: Particionamento de Equivalência</h3>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="165:1-165:29;4398-4426"><strong>Tela:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/recuperar-senha</code></p>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="167:1-171:86;4428-4771">
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Email vazio | Campo não preenchido | Botão não dispara envio
P2 | Email válido | Email em formato correto | Tela de confirmação exibida
P3 | Tentar outro email | Clique em "Tentar outro e-mail" | Formulário reiniciado

</div><!--EndFragment-->
</body>
</html>
Questão 13 — Implementação Robot Framework

Arquivo: recuperar_senha.robot

robot*** Settings ***
Library           SeleniumLibrary
Suite Setup       Abrir navegador na tela de recuperar senha
Suite Teardown    Fechar navegador

*** Variables ***
${URL}                   http://localhost:5173/recuperar-senha
${BROWSER}               chrome
${INPUT_EMAIL}           xpath=//input[@placeholder='seuemail@gmail.com']
${BOTAO_ENVIAR}          xpath=//button[normalize-space()='Enviar link de recuperação']
${BOTAO_TENTAR}          xpath=//button[normalize-space()='Tentar outro e-mail']
${TITULO_CONFIRMACAO}    xpath=//h6[contains(text(),'E-mail enviado')]

*** Test Cases ***
CT01 - Email vazio não dispara envio
    Dado que o usuário deixa o email em branco
    Quando clicar em enviar link
    Então a tela de confirmação não deve aparecer

CT02 - Email válido exibe confirmação
    Dado que o usuário preenche o email    usuario@email.com
    Quando clicar em enviar link
    Então a tela de confirmação deve aparecer

CT03 - Tentar outro email reinicia formulário
    Quando clicar em tentar outro e-mail
    Então o campo email deve estar vazio

*** Keywords ***
Abrir navegador na tela de recuperar senha
    Open Browser              ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário deixa o email em branco
    Clear Element Text    ${INPUT_EMAIL}

Dado que o usuário preenche o email
    [Arguments]    ${email}
    Clear Element Text    ${INPUT_EMAIL}
    Input Text            ${INPUT_EMAIL}    ${email}

Quando clicar em enviar link
    Click Button    ${BOTAO_ENVIAR}

Quando clicar em tentar outro e-mail
    Click Button    ${BOTAO_TENTAR}

Então a tela de confirmação deve aparecer
    Wait Until Element Is Visible    ${TITULO_CONFIRMACAO}    timeout=5s
    Element Should Be Visible        ${TITULO_CONFIRMACAO}

Então a tela de confirmação não deve aparecer
    Sleep                        1s
    Element Should Not Be Visible    ${TITULO_CONFIRMACAO}

Então o campo email deve estar vazio
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    ${valor}=    Get Value           ${INPUT_EMAIL}
    Should Be Empty                  ${valor}

Fechar navegador
    Close Browser
<html>
<body>
<!--StartFragment--><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="272:1-272:39;7561-7599">Questão 14 — Relatório de Execução</h3>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="274:1-280:38;7601-7822">
  |  
-- | --
Ferramenta | Robot Framework + SeleniumLibrary
Navegador | Google Chrome
Ambiente | Local
URL | http://localhost:5173/recuperar-senha
Data de execução | 18/06/2026

</div><!--EndFragment-->
</body>
</html> 
<img width="993" height="504" alt="image" src="https://github.com/user-attachments/assets/d4311cac-5256-43ce-9d4a-443b0c48573c" />
