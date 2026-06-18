## Modelagem: Tela de Cadastro

-Responsável: Letícia Rodrigues de Souza

**Técnica:** Tabela de Decisão

**Interface:** Tela de cadastro — `http://localhost:5176`

### Tabela de Decisão — Teste 1: Visibilidade da Senha

| Condição / Regra | CT-01 | CT-02 |
|---|---|---|
| R1 — Campos preenchidos corretamente | S | S |
| R2 — Senha visível ao clicar no ícone | S | N |
| Resultado esperado | Cadastro realizado | Senha permanece oculta |

### Casos de Teste Derivados — Teste 1

**CT-01 — Cadastro com dados válidos**

| Campo | Valor |
|-------|-------|
| Nome | Maria Teste |
| CPF | 123.456.789-00 |
| E-mail | maria@email.com |
| Senha | Senha@123 |
| Confirmar Senha | Senha@123 |

Resultado esperado: Formulário enviado com sucesso.

---

**CT-02 — Verificar visibilidade da senha**

| Campo | Valor |
|-------|-------|
| Senha | Senha@123 |
| Ação | Clicar no ícone do olho |

Resultado esperado: Campo senha muda de tipo `password` para `text`.

---

### Tabela de Decisão — Teste 2: Termos de Uso

| Condição / Regra | CT-03 | CT-04 |
|---|---|---|
| R1 — Campos preenchidos corretamente | S | S |
| R2 — Termos aceitos (checkbox marcado) | N | S |
| Resultado esperado | Cadastro bloqueado | Formulário enviado |

### Casos de Teste Derivados — Teste 2

**CT-03 — Cadastro sem aceitar os termos**

| Campo | Valor |
|-------|-------|
| Nome | Maria Teste |
| CPF | 123.456.789-00 |
| E-mail | maria@email.com |
| Senha | Senha@123 |
| Confirmar Senha | Senha@123 |
| Termos aceitos | Não |

Resultado esperado: Cadastro bloqueado — sistema não deve permitir o envio sem aceitar os termos.

---

**CT-04 — Cadastro aceitando os termos**

| Campo | Valor |
|-------|-------|
| Nome | Maria Teste |
| CPF | 123.456.789-00 |
| E-mail | maria@email.com |
| Senha | Senha@123 |
| Confirmar Senha | Senha@123 |
| Termos aceitos | Sim |

Resultado esperado: Formulário enviado com sucesso.

---

## Implementação — Robot Framework com SeleniumLibrary

**Suite de Teste 1 — test_registro.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}                 http://localhost:5176/
${BROWSER}             chrome

*** Test Cases ***
CT-01 - Cadastro com dados válidos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    xpath=//input[@placeholder='Digite seu nome..']    timeout=10s
    Input Text    xpath=//input[@placeholder='Digite seu nome..']    Maria Teste
    Input Text    xpath=//input[@placeholder='Digite seu CPF..']    123.456.789-00
    Input Text    xpath=//input[@placeholder='Digite seu e-mail..']    maria@email.com
    Input Password    xpath=//input[@placeholder='Crie uma senha forte']    Senha@123
    Input Password    xpath=//input[@placeholder='Digite a senha novamente']    Senha@123
    Click Button    xpath=//button[contains(text(),'Registrar')]
    Sleep    3s
    Close Browser

CT-02 - Verificar visibilidade da senha
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    xpath=//input[@placeholder='Crie uma senha forte']    timeout=10s
    Input Password    xpath=//input[@placeholder='Crie uma senha forte']    Senha@123
    ${tipo_antes}=    Get Element Attribute    xpath=//input[@placeholder='Crie uma senha forte']    type
    Should Be Equal    ${tipo_antes}    password
    Click Element    xpath=//input[@placeholder='Crie uma senha forte']/following-sibling::*
    ${tipo_depois}=    Get Element Attribute    xpath=//input[@placeholder='Crie uma senha forte']    type
    Should Be Equal    ${tipo_depois}    text
    Close Browser
```

**Suite de Teste 2 — test_termos.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}                 http://localhost:5176/
${BROWSER}             chrome

*** Test Cases ***
CT-03 - Cadastro sem aceitar os termos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    xpath=//input[@placeholder='Digite seu nome..']    timeout=10s
    Input Text    xpath=//input[@placeholder='Digite seu nome..']    Maria Teste
    Input Text    xpath=//input[@placeholder='Digite seu CPF..']    123.456.789-00
    Input Text    xpath=//input[@placeholder='Digite seu e-mail..']    maria@email.com
    Input Password    xpath=//input[@placeholder='Crie uma senha forte']    Senha@123
    Input Password    xpath=//input[@placeholder='Digite a senha novamente']    Senha@123
    Click Button    xpath=//button[contains(text(),'Registrar')]
    Sleep    3s
    Location Should Be    ${URL}
    Close Browser

CT-04 - Cadastro aceitando os termos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    xpath=//input[@placeholder='Digite seu nome..']    timeout=10s
    Input Text    xpath=//input[@placeholder='Digite seu nome..']    Maria Teste
    Input Text    xpath=//input[@placeholder='Digite seu CPF..']    123.456.789-00
    Input Text    xpath=//input[@placeholder='Digite seu e-mail..']    maria@email.com
    Input Password    xpath=//input[@placeholder='Crie uma senha forte']    Senha@123
    Input Password    xpath=//input[@placeholder='Digite a senha novamente']    Senha@123
    Select Checkbox    xpath=//input[@type='checkbox']
    Click Button    xpath=//button[contains(text(),'Registrar')]
    Sleep    3s
    Close Browser
```

**Execução dos testes**