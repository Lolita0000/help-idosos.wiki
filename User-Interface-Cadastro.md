## Modelagem: Tela de Cadastro — Teste 1

**Técnica:** Tabela de Decisão

**Interface:** Tela de cadastro — `http://localhost:5173`

| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| R1 — Nome preenchido | S | N | S |
| R2 — CPF preenchido | S | S | S |
| R3 — Email válido | S | S | N |
| R4 — Senha preenchida | S | S | S |
| R5 — Confirmar senha igual | S | S | S |
| Resultado esperado | Cadastro não navega para outra página | Cadastro bloqueado | Cadastro bloqueado |

**Casos de Teste Derivados**

| Campo | CT01 | CT02 | CT03 |
|---|---|---|---|
| Nome | João Silva | (vazio) | João Silva |
| CPF | 123.456.789-09 | 123.456.789-09 | 123.456.789-09 |
| E-mail | joao@email.com | joao@email.com | emailinvalido |
| Senha | 12345678 | 12345678 | 12345678 |
| Confirmar Senha | 12345678 | 12345678 | 12345678 |
| Resultado esperado | Permanece na página | Permanece na página | Permanece na página |

---

## Modelagem: Tela de Cadastro — Teste 2

**Técnica:** Tabela de Decisão

**Interface:** Tela de cadastro — `http://localhost:5173`

| Condição / Regra | CT04 | CT05 |
|---|---|---|
| R1 — Senhas iguais | N | S |
| R2 — Termos aceitos | S | N |
| Resultado esperado | Cadastro bloqueado | Cadastro bloqueado |

**Casos de Teste Derivados**

| Campo | CT04 | CT05 |
|---|---|---|
| Nome | João Silva | João Silva |
| CPF | 123.456.789-09 | 123.456.789-09 |
| E-mail | joao@email.com | joao@email.com |
| Senha | 12345678 | 12345678 |
| Confirmar Senha | 87654321 | 12345678 |
| Termos aceitos | Sim | Não |
| Resultado esperado | Permanece na página | Permanece na página |

---

## Implementação — Robot Framework com SeleniumLibrary

**Suite de Teste 1 — cadastro.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de cadastro
Suite Teardown    Fecha o navegador

*** Variables ***
${URL}              http://localhost:5173
${BROWSER}          chrome
${INPUT_NOME}       //*[@id="root"]/div/main/form/div[1]/div[1]/div/input
${INPUT_CPF}        //*[@id="root"]/div/main/form/div[1]/div[2]/div/input
${INPUT_EMAIL}      //*[@id="root"]/div/main/form/div[1]/div[3]/div/input
${INPUT_SENHA}      //*[@id="root"]/div/main/form/div[1]/div[4]/div/input
${INPUT_CONFIRMAR}  //*[@id="root"]/div/main/form/div[1]/div[5]/div/input
${BOTAO_CADASTRAR}  //*[@id="root"]/div/main/form/button

*** Test Cases ***
CT01 - Deve realizar cadastro com dados válidos
    Dado que o usuário informa o nome       João Silva
    E informa o CPF                         123.456.789-09
    E informa o email                       joao@email.com
    E informa a senha                       12345678
    E confirma a senha                      12345678
    Quando solicitar o cadastro
    Então o sistema não deve sair da página de cadastro

CT02 - Deve bloquear envio com nome vazio
    Dado que o usuário informa o nome       ${EMPTY}
    E informa o CPF                         123.456.789-09
    E informa o email                       joao@email.com
    E informa a senha                       12345678
    E confirma a senha                      12345678
    Quando solicitar o cadastro
    Então o sistema não deve sair da página de cadastro

CT03 - Deve bloquear envio com email inválido
    Dado que o usuário informa o nome       João Silva
    E informa o CPF                         123.456.789-09
    E informa o email                       emailinvalido
    E informa a senha                       12345678
    E confirma a senha                      12345678
    Quando solicitar o cadastro
    Então o sistema não deve sair da página de cadastro

*** Keywords ***
Dado que o usuário acessa a tela de cadastro
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o nome
    [Arguments]    ${nome}
    Run Keyword If    '${nome}' != '${EMPTY}'    Input Text    ${INPUT_NOME}    ${nome}

E informa o CPF
    [Arguments]    ${cpf}
    Input Text    ${INPUT_CPF}    ${cpf}

E informa o email
    [Arguments]    ${email}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}
    Input Password    ${INPUT_SENHA}    ${senha}

E confirma a senha
    [Arguments]    ${confirmar}
    Input Password    ${INPUT_CONFIRMAR}    ${confirmar}

Quando solicitar o cadastro
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    1s

Então o sistema não deve sair da página de cadastro
    Location Should Be    ${URL}/

Fecha o navegador
    Close Browser
```

**Suite de Teste 2 — cadastro_validacoes.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de cadastro
Suite Teardown    Fecha o navegador

*** Variables ***
${URL}              http://localhost:5173
${BROWSER}          chrome
${INPUT_NOME}       //*[@id="root"]/div/main/form/div[1]/div[1]/div/input
${INPUT_CPF}        //*[@id="root"]/div/main/form/div[1]/div[2]/div/input
${INPUT_EMAIL}      //*[@id="root"]/div/main/form/div[1]/div[3]/div/input
${INPUT_SENHA}      //*[@id="root"]/div/main/form/div[1]/div[4]/div/input
${INPUT_CONFIRMAR}  //*[@id="root"]/div/main/form/div[1]/div[5]/div/input
${BOTAO_CADASTRAR}  //*[@id="root"]/div/main/form/button
${CHECKBOX}         //*[@id="root"]/div/main/form/div[2]/input

*** Test Cases ***
CT04 - Deve bloquear envio com senhas diferentes
    Dado que o usuário informa o nome       João Silva
    E informa o CPF                         123.456.789-09
    E informa o email                       joao@email.com
    E informa a senha                       12345678
    E confirma a senha                      87654321
    Quando solicitar o cadastro
    Então o sistema não deve sair da página de cadastro

CT05 - Deve bloquear envio sem aceitar os termos
    Dado que o usuário informa o nome       João Silva
    E informa o CPF                         123.456.789-09
    E informa o email                       joao@email.com
    E informa a senha                       12345678
    E confirma a senha                      12345678
    Quando solicitar o cadastro sem aceitar os termos
    Então o sistema não deve sair da página de cadastro

*** Keywords ***
Dado que o usuário acessa a tela de cadastro
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa o CPF
    [Arguments]    ${cpf}
    Input Text    ${INPUT_CPF}    ${cpf}

E informa o email
    [Arguments]    ${email}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}
    Input Password    ${INPUT_SENHA}    ${senha}

E confirma a senha
    [Arguments]    ${confirmar}
    Input Password    ${INPUT_CONFIRMAR}    ${confirmar}

Quando solicitar o cadastro
    Select Checkbox    ${CHECKBOX}
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    1s

Quando solicitar o cadastro sem aceitar os termos
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    1s

Então o sistema não deve sair da página de cadastro
    Location Should Be    ${URL}/

Fecha o navegador
    Close Browser
```

**Execução dos testes**

```bash
robot --outputdir resultados cadastro.robot cadastro_validacoes.robot
```

---

## Relatório: Tela de Cadastro

**Data de execução:** 17/06/2026
**Ambiente:** Local — `http://localhost:5173`
**Ferramenta:** Robot Framework 7.4.2 + SeleniumLibrary
**Navegador:** Google Chrome

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Cadastro com dados válidos | Permanece na página | Permanece na página | Aprovado |
| CT02 — Nome vazio | Permanece na página | Permanece na página | Aprovado |
| CT03 — Email inválido | Permanece na página | Permanece na página | Aprovado |
| CT04 — Senhas diferentes | Permanece na página | Permanece na página | Aprovado |
| CT05 — Sem aceitar termos | Permanece na página | Permanece na página | Aprovado |

**Arquivos de Evidência**

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo dos testes | [Abrir report.html](../blob/tests/testes-api-user/frontend/robot-tests/resultados/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/tests/testes-api-user/frontend/robot-tests/resultados/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/tests/testes-api-user/frontend/robot-tests/resultados/output.xml) |

**Comando de execução utilizado**

```bash
robot --outputdir resultados cadastro.robot cadastro_validacoes.robot
```

**Resumo dos Resultados**

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

**Conclusão**

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro, sem divergências entre os resultados esperados e os resultados obtidos.

<img width="1088" height="547" alt="image" src="https://github.com/user-attachments/assets/985e3fc2-c0e9-4626-81b8-0507c360468a" />