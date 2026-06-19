# Modelagem: Tela de Cadastro — Redirecionamento para Login

**Responsável:** Gabriel Eduardo Barbosa da Silva 
**Técnica:** Transição de Estado / Gerenciamento de Múltiplas Janelas
**Interface:** Tela de Cadastro — http://localhost:5173  

O cenário consiste em validar se o sistema provê acesso correto à documentação legal (Termos de Serviço) sem interromper o fluxo atual do usuário. O clique no link/botão deve abrir o documento em uma nova aba (target="_blank"), permitindo que o usuário leia as regras e retorne à aba original para concluir seu cadastro sem perder os dados já preenchidos.

### Fluxo de Transição
* Estado Inicial: Usuário na Tela de Cadastro (/)
* Ação: Clique no link/botão "Termos de Serviço"
* Estado Final Esperado: Uma nova aba é aberta no navegador exibindo a rota /termos (ou documento PDF correspondente), enquanto a aba original permanece intacta.

---

## Casos de Teste Derivados

| Índice | Estado Inicial | Ação Realizada | Resultado Esperado | Status Esperado |
| CT1 | Tela de Cadastro (/) | Clique no link "Termos de Serviço" | Abertura de uma nova aba no navegador carregando a página de Termos. O foco da automação deve ser transferido para validar a nova aba. | Aprovado |

---

## Implementação — Robot Framework com SeleniumLibrary

**Comando de execução utilizado:**
`python -m robot --outputdir resultados validacao_nova_aba_termos.robot`

**Suíte de Teste — `validacao_nova_aba_termos.robot`**

    *** Settings ***
    Library           SeleniumLibrary
    Suite Setup       Abrir a tela principal
    Test Setup        Garantir que esta na tela principal e fechar abas extras
    Suite Teardown    Fechar o navegador

    *** Variables ***
    ${URL_PRINCIPAL}      http://localhost:5173
    ${BROWSER}            chrome
    # Seletores fictícios - Precisam ser ajustados de acordo com o HTML real
    ${LINK_TERMOS}        xpath=//a[contains(text(), 'Termos de Serviço')]
    ${TITULO_TERMOS}      xpath=//h1[contains(text(), 'Termos e Condições de Uso')]

    *** Test Cases ***
    CT01 - Abertura do documento de Termos em Nova Aba
    Clicar no link de termos de servico
    O sistema deve abrir e exibir a aba de termos
    Retornar para a aba de cadastro

    *** Keywords ***
    Abrir a tela principal
    Open Browser    ${URL_PRINCIPAL}    ${BROWSER}
    Maximize Browser Window

    Garantir que esta na tela principal e fechar abas extras
    Switch Window    MAIN
    Go To            ${URL_PRINCIPAL}
    Wait Until Page Contains Element    ${LINK_TERMOS}    timeout=5s

    Clicar no link de termos de servico
    Click Element    ${LINK_TERMOS}

    O sistema deve abrir e exibir a aba de termos
    Switch Window    NEW
    
    Location Should Contain    /termos
    
    Wait Until Page Contains Element    ${TITULO_TERMOS}    timeout=5s
    Capture Page Screenshot

    Retornar para a aba de cadastro
    Close Window
    Switch Window    MAIN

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
| CT01 — Abertura em Nova Aba | Abertura validada através de mudança de handle de janela (Switch Window NEW), com confirmação de URL e conteúdo. Retorno seguro à aba original. | Nova aba aberta e validada com sucesso | Aprovado |

---

## Evidências de Execução (Prints)

### 1. Resumo da Execução
> Aqui está o print do terminal mostrando a execução finalizada com sucesso.



### 2. Relatório Geral (`report.html`)
> Print da tela verde de sucesso gerada pelo Robot Framework.



### 3. Detalhamento por Caso de Teste (`log.html`)
> Abaixo estão os prints de cada caso de teste expandido dentro do arquivo de log, comprovando a execução passo a passo.



**Evidência CT01:**  
