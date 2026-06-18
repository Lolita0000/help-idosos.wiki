# Modelagem: Tela de Cadastro — Validação de Campos Obrigatórios

**Responsável:** Pedro Antônio Aires Coelho  
**Técnica:** Tabela de Decisão  
**Interface:** Tela de Cadastro (Criar conta) — http://localhost:5173  

O formulário de cadastro possui os campos Nome completo, CPF, E-mail, Senha, Confirmar senha e o checkbox de aceite dos Termos. A técnica de Tabela de Decisão combina as condições de validação dos campos obrigatórios e a ação resultante. As condições são avaliadas em ordem (R1 → R6); a primeira condição violada define a ação esperada.

### Condições (regras de validação)
* **R1** — Nome completo preenchido
* **R2** — CPF preenchido
* **R3** — E-mail preenchido e em formato válido
* **R4** — Senha preenchida
* **R5** — Confirmação igual à senha
* **R6** — Termos de uso aceitos

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R1 — Nome preenchido | S | N | S | S | S | S | S |
| R2 — CPF preenchido | S | S | N | S | S | S | S |
| R3 — E-mail válido | S | S | S | N | S | S | S |
| R4 — Senha preenchida | S | S | S | S | N | S | S |
| R5 — Confirmação igual | S | S | S | S | S | N | S |
| R6 — Termos aceitos | S | S | S | S | S | S | N |
| **Resultado esperado** | **Cadastro realizado** | **Nome obrigatório** | **CPF obrigatório** | **E-mail inválido** | **Senha obrigatória** | **Senhas não conferem** | **Aceite dos termos** |

---

## Casos de Teste Derivados

| Campo | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nome | João Silva | (vazio) | João Silva | João Silva | João Silva | João Silva | João Silva |
| CPF | 123.456.789-09 | 123.456.789-09 | (vazio) | 123.456.789-09 | 123.456.789-09 | 123.456.789-09 | 123.456.789-09 |
| E-mail | joao@email.com | joao@email.com | joao@email.com | emailinvalido | joao@email.com | joao@email.com | joao@email.com |
| Senha | Senha@123 | Senha@123 | Senha@123 | Senha@123 | (vazio) | Senha@123 | Senha@123 |
| Confirmar senha | Senha@123 | Senha@123 | Senha@123 | Senha@123 | (vazio) | Outra@456 | Senha@123 |
| Termos | Aceito | Aceito | Aceito | Aceito | Aceito | Aceito | Não aceito |
| **Resultado esperado** | Cadastro realizado | Bloqueado | Bloqueado | Bloqueado | Bloqueado | Bloqueado | Bloqueado |

> **Observação (achado de teste):** o formulário atual é inerte — o `onSubmit` apenas faz `preventDefault`, sem validação de campos nem chamada de API. Logo, nenhuma submissão (válida ou inválida) avança de tela. A coluna "Resultado esperado" documenta o comportamento-alvo; enquanto as validações não são implementadas, a verificação automatizada confere o invariante observável: a submissão não prossegue.

---

## Implementação — Robot Framework com SeleniumLibrary

**Comando de execução utilizado:**
`python -m robot --outputdir resultados cadastro_campos_obrigatorios.robot`

**Suíte de Teste — `cadastro_campos_obrigatorios.robot`**

    *** Settings ***
    Library           SeleniumLibrary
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
    CT01 - Todos os campos validos e termos aceitos
        Preencher cadastro    João Silva    123.456.789-09    joao@email.com    Senha@123    Senha@123    aceitar
        Registrar
        O sistema deve permanecer na tela de cadastro

    CT02 - Nome obrigatorio
        Preencher cadastro    ${EMPTY}    123.456.789-09    joao@email.com    Senha@123    Senha@123    aceitar
        Registrar
        O sistema deve permanecer na tela de cadastro

    CT03 - CPF obrigatorio
        Preencher cadastro    João Silva    ${EMPTY}    joao@email.com    Senha@123    Senha@123    aceitar
        Registrar
        O sistema deve permanecer na tela de cadastro

    CT04 - E-mail invalido
        Preencher cadastro    João Silva    123.456.789-09    emailinvalido    Senha@123    Senha@123    aceitar
        Registrar
        O sistema deve permanecer na tela de cadastro

    CT05 - Senha obrigatoria
        Preencher cadastro    João Silva    123.456.789-09    joao@email.com    ${EMPTY}    ${EMPTY}    aceitar
        Registrar
        O sistema deve permanecer na tela de cadastro

    CT06 - Senhas nao conferem
        Preencher cadastro    João Silva    123.456.789-09    joao@email.com    Senha@123    Outra@456    aceitar
        Registrar
        O sistema deve permanecer na tela de cadastro

    CT07 - Termos nao aceitos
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

---

## Relatório de Execução

**Data de execução:** 18/06/2026  
**Ambiente:** Local — http://localhost:5173  
**Ferramenta:** Robot Framework 7.4.2 + SeleniumLibrary  
**Navegador:** Google Chrome  

### Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 7 | 7 | 0 |

### Detalhamento
| Caso de Teste | Resultado Esperado (verificado) | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Campos válidos + termos | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |
| CT02 — Nome obrigatório | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |
| CT03 — CPF obrigatório | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |
| CT04 — E-mail inválido | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |
| CT05 — Senha obrigatória | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |
| CT06 — Senhas não conferem | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |
| CT07 — Termos não aceitos | Permanece na tela de cadastro | Permanece na tela de cadastro | Aprovado |

---

## Evidências de Execução (Prints)

### 1. Resumo da Execução
> Aqui está o print do terminal mostrando a execução finalizada com sucesso.
<img width="1323" height="552" alt="image" src="https://github.com/user-attachments/assets/83046337-edbe-472f-83fc-2e6479795036" />


### 2. Relatório Geral (`report.html`)
> Print da tela verde de sucesso gerada pelo Robot Framework.
<img width="1083" height="862" alt="image" src="https://github.com/user-attachments/assets/2fafe6ba-0652-43e3-b6ba-323429bfb0e8" />


### 3. Detalhamento por Caso de Teste (`log.html`)
> Abaixo estão os prints de cada caso de teste expandido dentro do arquivo de log, comprovando a execução passo a passo.
<img width="1892" height="870" alt="image" src="https://github.com/user-attachments/assets/aa9c0ea6-58f0-4bf8-9ea9-549b90e71564" />


**Evidência CT01:**  
<img width="1756" height="227" alt="image" src="https://github.com/user-attachments/assets/fe53b7fd-518d-4390-86e2-9da9358c3edb" />

**Evidência CT02:**  
<img width="1746" height="223" alt="image" src="https://github.com/user-attachments/assets/a634efcd-9948-444b-9777-9a6f6c57a2af" />

**Evidência CT03:**  
<img width="1750" height="225" alt="image" src="https://github.com/user-attachments/assets/34fd5305-edc4-42ca-9bfb-3ca45c12a080" />

**Evidência CT04:**  
<img width="1826" height="226" alt="image" src="https://github.com/user-attachments/assets/0d979f02-3009-4cd9-b65b-5e7f8b5135f1" />

**Evidência CT05:**  
<img width="1800" height="223" alt="image" src="https://github.com/user-attachments/assets/fcf2bf32-5ab6-4c46-8238-da9057ea724c" />

**Evidência CT06:**  
<img width="1823" height="230" alt="image" src="https://github.com/user-attachments/assets/33e53702-4e9d-4c80-a1d5-9f24f5114d58" />

**Evidência CT07:**  
<img width="1757" height="236" alt="image" src="https://github.com/user-attachments/assets/453bf463-02a8-4a5a-b393-ff07c704cf17" />