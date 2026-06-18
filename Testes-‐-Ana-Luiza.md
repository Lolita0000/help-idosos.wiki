<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal">Vou montar os dois testes completos. Vou usar seletores baseados no código que você me mandou (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">type</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">placeholder</code>, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">xpath</code>) já que não há <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">id</code> explícito.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">TESTE 1 — Tela de Login</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Modelagem (Questão 9)</h4>
<p class="font-claude-response-body break-words whitespace-normal"><strong>Modelagem de Teste de Interface — Tabela de Decisão</strong><br>
<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Tela: /login</code></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Email preenchido | S | N | S | S
R2 — Email em formato válido | S | S | N | S
R3 — Senha preenchida | S | S | S | N
Resultado esperado | Login realizado | Email obrigatório | Email inválido | Senha obrigatória

</div><!--EndFragment-->
</body>
</html>Vou montar os dois testes completos. Vou usar seletores baseados no código que você me mandou (type, placeholder, xpath) já que não há id explícito.

TESTE 1 — Tela de Login
Modelagem (Questão 9)
Modelagem de Teste de Interface — Tabela de Decisão

Tela: /login
Condição / RegraCT01CT02CT03CT04R1 — Email preenchidoSNSSR2 — Email em formato válidoSSNSR3 — Senha preenchidaSSSNResultado esperadoLogin realizadoEmail obrigatórioEmail inválidoSenha obrigatória
Casos de Teste Derivados
CT01 — Login com dados válidos
CampoValorEmail[usuario@email.com](mailto:usuario@email.com)Senha12345678Resultado esperado: Usuário redirecionado para o dashboard.
CT02 — Email não preenchido
CampoValorEmail(vazio)Senha12345678Resultado esperado: Campo de email marcado como inválido pelo navegador.
CT03 — Email em formato inválido
CampoValorEmailusuarioemail.comSenha12345678Resultado esperado: Campo de email marcado como inválido pelo navegador.
CT04 — Senha não preenchida
CampoValorEmail[usuario@email.com](mailto:usuario@email.com)Senha(vazio)Resultado esperado: Campo de senha marcado como inválido pelo navegador.

Implementação — Robot Framework (Questão 10)
login.robot
robot*** Settings ***
Library           SeleniumLibrary
Suite Setup       Abrir navegador na tela de login
Suite Teardown    Fechar navegador

*** Variables ***
${URL}              http://localhost:5173/login
${BROWSER}          chrome
${INPUT_EMAIL}      xpath=//input[@type='email']
${INPUT_SENHA}      xpath=//input[@type='password']
${BOTAO_ENTRAR}     xpath=//button[normalize-space()='Entrar']

*** Test Cases ***
CT01 - Login com dados válidos
    Dado que o usuário preenche o email      usuario@email.com
    E preenche a senha                       12345678
    Quando clicar no botão Entrar
    Então a URL deve mudar do login

CT02 - Email não preenchido
    Dado que o usuário preenche o email      ${EMPTY}
    E preenche a senha                       12345678
    Quando clicar no botão Entrar
    Então o campo email deve ser inválido

CT03 - Email em formato inválido
    Dado que o usuário preenche o email      usuarioemail.com
    E preenche a senha                       12345678
    Quando clicar no botão Entrar
    Então o campo email deve ser inválido

CT04 - Senha não preenchida
    Dado que o usuário preenche o email      usuario@email.com
    E preenche a senha                       ${EMPTY}
    Quando clicar no botão Entrar
    Então o campo senha deve ser inválido

*** Keywords ***
Abrir navegador na tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário preenche o email
    [Arguments]    ${email}
    Clear Element Text    ${INPUT_EMAIL}
    Input Text    ${INPUT_EMAIL}    ${email}

E preenche a senha
    [Arguments]    ${senha}
    Clear Element Text    ${INPUT_SENHA}
    Input Text    ${INPUT_SENHA}    ${senha}

Quando clicar no botão Entrar
    Click Button    ${BOTAO_ENTRAR}

Então a URL deve mudar do login
    Sleep    1s
    Location Should Not Contain    /login

Então o campo email deve ser inválido
    ${valid}=    Execute Javascript
    ...    return document.querySelector("input[type='email']").validity.valid
    Should Be Equal    ${valid}    ${False}

Então o campo senha deve ser inválido
    ${valid}=    Execute Javascript
    ...    return document.querySelector("input[type='password']").validity.valid
    Should Be Equal    ${valid}    ${False}

Fechar navegador
    Close Browser

Relatório (Questão 11)
Endpoint testado: Tela /login
ItemValorFerramentaRobot Framework + SeleniumLibraryNavegadorGoogle ChromeAmbienteLocalURLhttp://localhost:5173/loginData de execução18/06/2026
Caso de TesteResultado EsperadoResultado ObtidoStatusCT01 — Login válidoRedirecionado para dashboard——CT02 — Email vazioCampo inválido——CT03 — Email inválidoCampo inválido——CT04 — Senha vaziaCampo inválido——


TESTE 2 — Tela de Recuperar Senha
Modelagem (Questão 12)
Modelagem de Teste de Interface — Particionamento de Equivalência

Tela: /recuperar-senha
ÍndicePartiçãoDescriçãoResultado EsperadoP1Email vazioCampo não preenchidoBotão não dispara envioP2Email válidoEmail em formato corretoTela de confirmação exibidaP3Tentar outro emailClique em "Tentar outro e-mail"Formulário reiniciado
Casos de Teste Derivados
CT01 — Email vazio
CampoValorEmail(vazio)Resultado esperado: Nada acontece ao clicar em enviar.
CT02 — Email válido
CampoValorEmail[usuario@email.com](mailto:usuario@email.com)Resultado esperado: Tela de confirmação com mensagem "E-mail enviado!".
CT03 — Tentar outro email
CampoValorAçãoClicar em "Tentar outro e-mail"Resultado esperado: Formulário reiniciado, campo email vazio.

Implementação — Robot Framework (Questão 13)
recuperar_senha.robot
robot*** Settings ***
Library           SeleniumLibrary
Suite Setup       Abrir navegador na tela de recuperar senha
Suite Teardown    Fechar navegador

*** Variables ***
${URL}                  http://localhost:5173/recuperar-senha
${BROWSER}              chrome
${INPUT_EMAIL}          xpath=//input[@placeholder='seuemail@gmail.com']
${BOTAO_ENVIAR}         xpath=//button[normalize-space()='Enviar link de recuperação']
${BOTAO_TENTAR}         xpath=//button[normalize-space()='Tentar outro e-mail']
${TITULO_CONFIRMACAO}   xpath=//h6[contains(text(),'E-mail enviado')]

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
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário deixa o email em branco
    Clear Element Text    ${INPUT_EMAIL}

Dado que o usuário preenche o email
    [Arguments]    ${email}
    Clear Element Text    ${INPUT_EMAIL}
    Input Text    ${INPUT_EMAIL}    ${email}

Quando clicar em enviar link
    Click Button    ${BOTAO_ENVIAR}

Quando clicar em tentar outro e-mail
    Click Button    ${BOTAO_TENTAR}

Então a tela de confirmação deve aparecer
    Wait Until Element Is Visible    ${TITULO_CONFIRMACAO}    timeout=5s
    Element Should Be Visible        ${TITULO_CONFIRMACAO}

Então a tela de confirmação não deve aparecer
    Sleep    1s
    Element Should Not Be Visible    ${TITULO_CONFIRMACAO}

Então o campo email deve estar vazio
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    ${valor}=    Get Value           ${INPUT_EMAIL}
    Should Be Empty                  ${valor}

Fechar navegador
    Close Browser

Relatório (Questão 14)
Tela testada: /recuperar-senha
ItemValorFerramentaRobot Framework + SeleniumLibraryNavegadorGoogle ChromeAmbienteLocalURLhttp://localhost:5173/recuperar-senhaData de execução18/06/2026
Caso de TesteResultado EsperadoResultado ObtidoStatusCT01 — Email vazioConfirmação não aparece——CT02 — Email válidoTela "E-mail enviado!"——CT03 — Tentar outro emailFormulário reiniciado—— 
<img width="993" height="504" alt="image" src="https://github.com/user-attachments/assets/d4311cac-5256-43ce-9d4a-443b0c48573c" />
