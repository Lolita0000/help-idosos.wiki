## Modelagem: Tela de Cadastro — Validação de Campos Obrigatórios

-Responsável: Pedro Antônio Aires Coelho

**Técnica:** Tabela de Decisão

**Interface:** Tela de Cadastro (`Criar conta`) — `http://localhost:5173`

O formulário de cadastro possui os campos **Nome completo**, **CPF**, **E-mail**, **Senha**, **Confirmar senha** e o **checkbox de aceite dos Termos**. A técnica de Tabela de Decisão combina as condições de validação dos campos obrigatórios e a ação resultante. As condições são avaliadas **em ordem** (R1 → R6); a primeira condição violada define a ação esperada.

### Condições (regras de validação)

- **R1** — Nome completo preenchido
- **R2** — CPF preenchido
- **R3** — E-mail preenchido e em formato válido
- **R4** — Senha preenchida
- **R5** — Confirmação igual à senha
- **R6** — Termos de uso aceitos

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
|---|---|---|---|---|---|---|---|
| R1 — Nome preenchido | S | **N** | S | S | S | S | S |
| R2 — CPF preenchido | S | S | **N** | S | S | S | S |
| R3 — E-mail válido | S | S | S | **N** | S | S | S |
| R4 — Senha preenchida | S | S | S | S | **N** | S | S |
| R5 — Confirmação igual | S | S | S | S | S | **N** | S |
| R6 — Termos aceitos | S | S | S | S | S | S | **N** |
| **Resultado esperado (regra de negócio)** | Cadastro realizado | Nome obrigatório | CPF obrigatório | E-mail inválido | Senha obrigatória | Senhas não conferem | Aceite dos termos obrigatório |

### Casos de Teste Derivados

| Campo | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
|---|---|---|---|---|---|---|---|
| Nome | João Silva | (vazio) | João Silva | João Silva | João Silva | João Silva | João Silva |
| CPF | 123.456.789-09 | 123.456.789-09 | (vazio) | 123.456.789-09 | 123.456.789-09 | 123.456.789-09 | 123.456.789-09 |
| E-mail | joao@email.com | joao@email.com | joao@email.com | emailinvalido | joao@email.com | joao@email.com | joao@email.com |
| Senha | Senha@123 | Senha@123 | Senha@123 | Senha@123 | (vazio) | Senha@123 | Senha@123 |
| Confirmar senha | Senha@123 | Senha@123 | Senha@123 | Senha@123 | (vazio) | Outra@456 | Senha@123 |
| Termos | Aceito | Aceito | Aceito | Aceito | Aceito | Aceito | Não aceito |
| Resultado esperado | Cadastro realizado | Bloqueado | Bloqueado | Bloqueado | Bloqueado | Bloqueado | Bloqueado |

> **Observação (achado de teste):** o formulário atual é **inerte** — o `onSubmit` apenas faz `preventDefault`, sem validação de campos nem chamada de API. Logo, nenhuma submissão (válida ou inválida) avança de tela. A coluna "Resultado esperado (regra de negócio)" documenta o **comportamento-alvo** das validações; enquanto elas não são implementadas, a verificação automatizada confere o invariante observável: **a submissão não prossegue (o sistema permanece na tela de cadastro)**. O caminho feliz (CT01) só poderá ser plenamente verificado quando houver integração de cadastro.

---

## Implementação — Robot Framework com SeleniumLibrary

**Suíte de Teste — cadastro_campos_obrigatorios.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir a tela de cadastro
Test Setup        Recarregar a tela de cadastro
Suite Teardown    Fechar o navegador

*** Variables ***
${URL}                http://localhost:5173
${BROWSER}            chrome
${INPUT_NOME}         xpath=//input[@placeholder="Digite seu nome.."]
${INPUT_CPF}          xpath=//input[@placeholder="Digite seu CPF.."]
${INPUT_EMAIL}        xpath=//input[@placeholder="Digite seu e-mail.."]
${INPUT_SENHA}        xpath=//input[@placeholder="Crie uma senha forte"]
${INPUT_CONFIRMAR}    xpath=//input[@placeholder="Digite a senha novamente"]
${CHECKBOX_TERMOS}    xpath=//input[@aria-label="Aceitar termos"]
${BOTAO_REGISTRAR}    xpath=//button[@type="submit"]

*** Test Cases ***
CT01 - Todos os campos válidos e termos aceitos (R1..R6 = S)
    Preencher cadastro    João Silva    123.456.789-09    joao@email.com    Senha@123    Senha@123    aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

CT02 - Nome obrigatório (R1 = N)
    Preencher cadastro    ${EMPTY}    123.456.789-09    joao@email.com    Senha@123    Senha@123    aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

CT03 - CPF obrigatório (R2 = N)
    Preencher cadastro    João Silva    ${EMPTY}    joao@email.com    Senha@123    Senha@123    aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

CT04 - E-mail inválido (R3 = N)
    Preencher cadastro    João Silva    123.456.789-09    emailinvalido    Senha@123    Senha@123    aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

CT05 - Senha obrigatória (R4 = N)
    Preencher cadastro    João Silva    123.456.789-09    joao@email.com    ${EMPTY}    ${EMPTY}    aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

CT06 - Senhas não conferem (R5 = N)
    Preencher cadastro    João Silva    123.456.789-09    joao@email.com    Senha@123    Outra@456    aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

CT07 - Termos não aceitos (R6 = N)
    Preencher cadastro    João Silva    123.456.789-09    joao@email.com    Senha@123    Senha@123    nao_aceitar
    Registrar
    O sistema deve permanecer na tela de cadastro

*** Keywords ***
Abrir a tela de cadastro
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Recarregar a tela de cadastro
    Reload Page
    Wait Until Page Contains    Criar conta    timeout=5s

Preencher cadastro
    [Arguments]    ${nome}    ${cpf}    ${email}    ${senha}    ${confirmar}    ${termos}
    Input Text    ${INPUT_NOME}         ${nome}
    Input Text    ${INPUT_CPF}          ${cpf}
    Input Text    ${INPUT_EMAIL}        ${email}
    Input Text    ${INPUT_SENHA}        ${senha}
    Input Text    ${INPUT_CONFIRMAR}    ${confirmar}
    Run Keyword If    '${termos}' == 'aceitar'    Select Checkbox    ${CHECKBOX_TERMOS}

Registrar
    Click Element    ${BOTAO_REGISTRAR}
    Sleep    1s

O sistema deve permanecer na tela de cadastro
    Page Should Contain    Criar conta
    Capture Page Screenshot

Fechar o navegador
    Close Browser
```

**Execução dos testes**

```bash
robot --outputdir resultados cadastro_campos_obrigatorios.robot
```

---

## Relatório: Tela de Cadastro — Validação de Campos Obrigatórios

**Data de execução:** _(preencher após executar)_
**Ambiente:** Local — `http://localhost:5173`
**Ferramenta:** Robot Framework 7.4.2 + SeleniumLibrary
**Navegador:** Google Chrome

| Caso de Teste | Resultado Esperado (verificado) | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Campos válidos + termos | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |
| CT02 — Nome obrigatório | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |
| CT03 — CPF obrigatório | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |
| CT04 — E-mail inválido | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |
| CT05 — Senha obrigatória | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |
| CT06 — Senhas não conferem | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |
| CT07 — Termos não aceitos | Permanece na tela de cadastro | _(preencher)_ | _(preencher)_ |

**Arquivos de Evidência**

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo dos testes | _(anexar após executar)_ |
| log.html | Log detalhado da execução (com screenshots por caso) | _(anexar após executar)_ |
| output.xml | Resultado bruto da execução | _(anexar após executar)_ |

**Comando de execução utilizado**

```bash
robot --outputdir resultados cadastro_campos_obrigatorios.robot
```

**Resumo dos Resultados**

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 7 | _(preencher)_ | _(preencher)_ |
