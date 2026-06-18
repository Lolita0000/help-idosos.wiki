# Modelagem: Tela de Recuperação de Senha — Teste 1

**Responsável:** Pedro Antônio Aires Coelho  
**Técnica:** Partição de Equivalência  
**Interface:** Tela de Recuperação de Senha (/RecuperarSenha) — http://localhost:5173  

A tela possui um único campo (e-mail) e o botão "Enviar link de recuperação". A única condição avaliada pelo sistema é se o campo está preenchido (após trim). O domínio de entrada do campo e-mail é dividido nas seguintes classes:

| Classe | Tipo | Valor de exemplo | Resultado esperado |
| :--- | :--- | :--- | :--- |
| E-mail preenchido | Válida | maria@email.com | Avança para a confirmação — exibe "E-mail enviado!" com o e-mail informado |
| Campo vazio | Inválida | (vazio) | Permanece no formulário; nada é enviado |
| Apenas espaços em branco | Inválida | " " | Permanece no formulário (o trim zera a entrada) |

---

## Casos de Teste Derivados

| Campo | CT01 | CT02 | CT03 |
| :--- | :--- | :--- | :--- |
| **E-mail** | maria@email.com | (vazio) | " " (3 espaços) |
| **Resultado esperado** | Exibe "E-mail enviado!" | Permanece no formulário | Permanece no formulário |

> **Observação (achado de teste):** a tela não valida o formato do e-mail — qualquer texto não vazio cai na classe válida. Uma entrada malformada como `mariaemail.com` também avança para "E-mail enviado!". Além disso, não existe endpoint de recuperação no backend ainda; a tela apenas alterna para o estado de confirmação no cliente. Recomenda-se adicionar validação de formato e o fluxo real de envio antes de cobrir essas classes adicionais.

---

## Implementação — Robot Framework com SeleniumLibrary

**Pré-requisito:** o `App.tsx` atual renderiza apenas a tela de cadastro. Para executar a suíte, foi necessário alterar a renderização inicial para o componente `<RecuperarSenha />`.

**Comando de execução utilizado:**
`python -m robot --outputdir resultados recuperar_senha.robot`

**Suíte de Teste — `recuperar_senha.robot`**

    *** Settings ***
    Library           SeleniumLibrary
    Suite Setup       Dado que o usuário acessa a tela de recuperação de senha
    Test Setup        Recarregar para o estado inicial
    Suite Teardown    Fecha o navegador

    *** Variables ***
    ${URL}              http://localhost:5173
    ${BROWSER}          chrome
    ${INPUT_EMAIL}      xpath=//input[@placeholder="seuemail@gmail.com"]
    ${BOTAO_ENVIAR}     xpath=//button[contains(., "Enviar link de recuperação")]

    *** Test Cases ***
    CT01 - E-mail preenchido deve avancar para a confirmacao
        Dado que o usuário informa o e-mail    maria@email.com
        Quando solicitar o link de recuperação
        Então a tela de confirmação deve ser exibida

    CT02 - Campo vazio nao deve enviar
        Quando solicitar o link de recuperação
        Então o sistema deve permanecer no formulário

    CT03 - Apenas espacos em branco nao deve enviar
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

---

## Relatório de Execução

**Data de execução:** 18/06/2026  
**Ambiente:** Local — http://localhost:5173  
**Ferramenta:** Robot Framework 7.4.2 + SeleniumLibrary  
**Navegador:** Google Chrome  

### Resumo dos Resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

### Detalhamento
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| CT01 — E-mail preenchido | Exibe "E-mail enviado!" | Exibe "E-mail enviado!" | Aprovado |
| CT02 — Campo vazio | Permanece no formulário | Permanece no formulário | Aprovado |
| CT03 — Apenas espaços | Permanece no formulário | Permanece no formulário | Aprovado |

---

## Evidências de Execução (Prints)

### 1. Resumo da Execução
> Aqui está o print do terminal mostrando a execução finalizada com sucesso.

<img width="1217" height="363" alt="image" src="https://github.com/user-attachments/assets/33c6191c-6baf-4bad-83e4-532cde3d308d" />

### 2. Relatório Geral (`report.html`)
> Print da tela verde de sucesso gerada pelo Robot Framework.

<img width="1108" height="862" alt="image" src="https://github.com/user-attachments/assets/6c94ed75-e00a-42d4-ba60-4c51ca250eb8" />

### 3. Detalhamento por Caso de Teste (`log.html`)
> Abaixo estão os prints de cada caso de teste expandido dentro do arquivo de log, comprovando a execução passo a passo.
<img width="1913" height="752" alt="image" src="https://github.com/user-attachments/assets/e9aab97b-6ecb-4d15-b170-9081dc8c2b0b" />

**Evidência CT01:** 
<img width="1736" height="217" alt="image" src="https://github.com/user-attachments/assets/946663c7-7738-4ea3-bbef-9e8726f381e7" />

**Evidência CT02:** 
<img width="1746" height="195" alt="image" src="https://github.com/user-attachments/assets/d2394244-a958-4b69-82da-8e06d5bc7c2f" />

**Evidência CT03:**
<img width="1735" height="220" alt="image" src="https://github.com/user-attachments/assets/e17c131f-4f23-4eef-b057-3becaa4be737" />
