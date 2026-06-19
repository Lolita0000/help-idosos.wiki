# Modelagem: Tela de Cadastro — Validação de Campos Obrigatórios

**Responsável:** Gabriel Eduardo Barbosa da Silva 
**Técnica:** Transição de Estado / Fluxo de Navegação Básica 
**Interface:** Tela de Cadastro — http://localhost:5173  

O cenário consiste em validar o fluxo de navegação primário do usuário não autenticado. A partir da tela inicial, o usuário deve ser capaz de acionar o botão de "Entrar" e ser corretamente redirecionado para a rota de autenticação (Tela de Login). Como não há lógicas condicionais complexas ou múltiplas entradas de dados, a técnica de Tabela de Decisão não se aplica. O foco é a validação da transição entre os estados da UI.

### Fluxo de Transição
* Estado Inicial: Usuário na Landing Page (/)
* Ação: Clique no botão "Entrar" (Login)
* Estado Final Esperado: Usuário na Tela de Login (/login)

---

## Casos de Teste Derivados

| Índice | Estado Inicial | Ação Realizada | Resultado Esperado | Status Esperado |
| CT1 | Tela Inicial (`/`) | Clique no botão "Entrar" | Redirecionamento para a Tela de Login, exibindo o formulário de acesso. | Aprovado |

---

## Implementação — Robot Framework com SeleniumLibrary

**Comando de execução utilizado:**
`python -m robot --outputdir resultados validacao_navegacao_login.robot`

**Suíte de Teste — `validacao_navegacao_login.robot`**

    *** Settings ***
    Library           SeleniumLibrary
    Suite Setup       Abrir a tela inicial
    Test Setup        Garantir que esta na tela inicial
    Suite Teardown    Fechar o navegador

    *** Variables ***
    ${URL}                http://localhost:5173
    ${BROWSER}            chrome
    ${BOTAO_ENTRAR}       xpath=//button[contains(text(), 'Entrar')]
    ${FORMULARIO_LOGIN}   xpath=//form[@id='form-login']

    *** Test Cases ***
    CT01 - Navegacao da Tela Inicial para a Tela de Login
    Clicar no botao entrar
    O sistema deve redirecionar para a tela de login

    *** Keywords ***
    Abrir a tela inicial
    Open Browser    ${URL_INICIAL}    ${BROWSER}
    Maximize Browser Window

    Garantir que esta na tela inicial
    Go To           ${URL_INICIAL}
    Wait Until Page Contains Element    ${BOTAO_ENTRAR}    timeout=5s

    Clicar no botao entrar
    Click Element   ${BOTAO_ENTRAR}

    O sistema deve redirecionar para a tela de login
    Location Should Contain    /login
    
    # Verifica elementos visuais da nova tela
    Wait Until Page Contains Element    ${FORMULARIO_LOGIN}    timeout=5s
    Page Should Contain                 ${TEXTO_LOGIN}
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
| 1 | 1 | 0 |

### Detalhamento
| Caso de Teste | Resultado Esperado (verificado) | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — Navegação Tela Inicial > Login | Redirecionamento para a Tela de Login confirmado via URL e elemento visual em tela | Redirecionou para a tela de login com sucesso | Aprovado |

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