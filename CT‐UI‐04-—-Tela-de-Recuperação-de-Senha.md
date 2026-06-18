## Modelagem: Tela de Recuperação de Senha — Teste 1

-Responsável: Pedro Antônio Aires Coelho

**Técnica:** Partição de Equivalência

**Interface:** Tela de Recuperação de Senha (`/RecuperarSenha`) — `http://localhost:5173`

A tela possui um único campo (**e-mail**) e o botão **"Enviar link de recuperação"**. A única condição avaliada pelo sistema é se o campo está preenchido (após `trim`). O domínio de entrada do campo e-mail é dividido nas seguintes classes:

| Classe | Tipo | Valor de exemplo | Resultado esperado |
|---|---|---|---|
| E-mail preenchido | Válida | `maria@email.com` | Avança para a confirmação — exibe "E-mail enviado!" com o e-mail informado |
| Campo vazio | Inválida | `(vazio)` | Permanece no formulário; nada é enviado |
| Apenas espaços em branco | Inválida | `"   "` | Permanece no formulário (o `trim` zera a entrada) |

**Casos de Teste Derivados**

| Campo | CT01 | CT02 | CT03 |
|---|---|---|---|
| E-mail | maria@email.com | (vazio) | "   " (3 espaços) |
| Resultado esperado | Exibe "E-mail enviado!" | Permanece no formulário | Permanece no formulário |

> **Observação (achado de teste):** a tela **não valida o formato** do e-mail — qualquer texto não vazio cai na classe válida. Uma entrada malformada como `mariaemail.com` também avança para "E-mail enviado!". Além disso, **não existe endpoint de recuperação no backend** ainda; a tela apenas alterna para o estado de confirmação no cliente. Recomenda-se adicionar validação de formato e o fluxo real de envio antes de cobrir essas classes adicionais.

---

## Implementação — Robot Framework com SeleniumLibrary

> **Pré-requisito para reproduzir:** o `App.tsx` atual renderiza apenas a tela de cadastro (`<RegisterView />`), sem rota para a recuperação de senha. Para executar a suíte, torne a tela acessível em `http://localhost:5173` — por exemplo, renderizando `<RecuperarSenha />` no `App.tsx` ou configurando uma rota `/RecuperarSenha`.

**Suíte de Teste — recuperar_senha.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de recuperação de senha
Test Setup        Recarregar para o estado inicial
Suite Teardown    Fecha o navegador

*** Variables ***
${URL}              http://localhost:5173
${BROWSER}          chrome
${INPUT_EMAIL}      xpath=//input[@placeholder="seuemail@gmail.com"]
${BOTAO_ENVIAR}     xpath=//button[contains(., "Enviar link de recuperação")]

*** Test Cases ***
CT01 - E-mail preenchido deve avançar para a confirmação
    Dado que o usuário informa o e-mail    maria@email.com
    Quando solicitar o link de recuperação
    Então a tela de confirmação deve ser exibida

CT02 - Campo vazio não deve enviar
    Quando solicitar o link de recuperação
    Então o sistema deve permanecer no formulário

CT03 - Apenas espaços em branco não deve enviar
    Dado que o usuário informa o e-mail    ${SPACE * 3}
    Quando solicitar o link de recuperação
    Então o sistema deve permanecer no formulário

*** Keywords ***
Dado que o usuário acessa a tela de recuperação de senha
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Recarregar para o estado inicial
    Reload Page
    Wait Until Page Contains    Recuperar senha    timeout=5s

Dado que o usuário informa o e-mail
    [Arguments]    ${email}
    Input Text    ${INPUT_EMAIL}    ${email}

Quando solicitar o link de recuperação
    Click Button    ${BOTAO_ENVIAR}
    Sleep    1s

Então a tela de confirmação deve ser exibida
    Wait Until Page Contains    E-mail enviado!    timeout=5s

Então o sistema deve permanecer no formulário
    Page Should Contain    Recuperar senha
    Page Should Not Contain    E-mail enviado!

Fecha o navegador
    Close Browser
```

**Execução dos testes**

```bash
robot --outputdir resultados recuperar_senha.robot
```

---

## Relatório: Tela de Recuperação de Senha

**Data de execução:** _(preencher após executar)_
**Ambiente:** Local — `http://localhost:5173`
**Ferramenta:** Robot Framework 7.4.2 + SeleniumLibrary
**Navegador:** Google Chrome

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — E-mail preenchido | Exibe "E-mail enviado!" | _(preencher)_ | _(preencher)_ |
| CT02 — Campo vazio | Permanece no formulário | _(preencher)_ | _(preencher)_ |
| CT03 — Apenas espaços | Permanece no formulário | _(preencher)_ | _(preencher)_ |

**Arquivos de Evidência**

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo dos testes | _(anexar após executar)_ |
| log.html | Log detalhado da execução | _(anexar após executar)_ |
| output.xml | Resultado bruto da execução | _(anexar após executar)_ |

**Comando de execução utilizado**

```bash
robot --outputdir resultados recuperar_senha.robot
```

**Resumo dos Resultados**

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | _(preencher)_ | _(preencher)_ |


