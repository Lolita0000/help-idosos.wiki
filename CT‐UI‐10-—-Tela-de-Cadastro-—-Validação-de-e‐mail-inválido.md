## Modelagem do Teste — Particionamento de Equivalência

### Interface
Tela de Cadastro de Usuário

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|----------|----------|----------|----------|
| P1 | E-mail válido | E-mail em formato válido | Cadastro permitido |
| P2 | E-mail inválido | E-mail sem formato válido | Cadastro bloqueado |

---

## Caso de Teste

### CT01 — E-mail inválido

### Dados Informados

| Campo | Valor |
|----------|----------|
| Nome | Ana Teste |
| CPF | 12345678909 |
| E-mail | anaemail.com |
| Senha | 12345678 |

### Resultado Esperado

O sistema deve impedir o cadastro quando um e-mail inválido for informado.

---

# Implementação — Robot Framework + SeleniumLibrary

## Arquivo

cadastro_validacoes.robot

## Código Utilizado

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir tela de cadastro
Suite Teardown    Fechar navegador

*** Variables ***
${URL}        http://localhost:5173/
${BROWSER}    chrome

*** Test Cases ***
CT-UI-10 - Deve bloquear cadastro com email invalido
    Preencher formulario    Ana Teste    12345678909    anaemail.com    12345678
    Clicar em criar conta
    Page Should Contain    inválido

*** Keywords ***
Abrir tela de cadastro
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    1s

Preencher formulario
    [Arguments]    ${nome}    ${cpf}    ${email}    ${senha}
    Input Text        xpath=(//input)[1]    ${nome}
    Input Text        xpath=(//input)[2]    ${cpf}
    Input Text        xpath=(//input)[3]    ${email}
    Input Password    xpath=(//input)[4]    ${senha}

Clicar em criar conta
    Click Button    xpath=//button
    Sleep    1s

Fechar navegador
    Close Browser
```

---

# Execução do Teste

## Comando Executado

```powershell
robot cadastro_validacoes.robot
```

---

# Relatório de Execução

## Ambiente de Teste

| Item | Valor |
|----------|----------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5173 |
| Sistema Operacional | Windows |

---

## Resultado Obtido

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|----------|----------|----------|----------|
| CT-UI-10 — E-mail inválido | Cadastro bloqueado com mensagem de e-mail inválido | A mensagem esperada não foi exibida | Reprovado |

---

## Evidência da Execução

### Evidência 01 — Report do Robot Framework

Inserir print do arquivo report.html mostrando:

CT-UI-10 - Deve bloquear cadastro com email invalido | FAIL

<img width="909" height="632" alt="image" src="https://github.com/user-attachments/assets/209291c1-2fa6-41b8-8029-80245422b7f8" />


---

### Evidência 02 — Log do Robot Framework

Inserir print do arquivo log.html mostrando o erro:

Page should have contained text 'inválido' but did not.

<img width="1802" height="821" alt="image" src="https://github.com/user-attachments/assets/4da6709e-a3b7-458f-a168-0c3c8496474b" />


---

# Arquivos Gerados

Após a execução foram gerados automaticamente:

| Arquivo | Descrição |
|----------|----------|
| report.html | Resumo executivo da execução |
| log.html | Log detalhado da execução |
| output.xml | Resultado bruto da execução |

---

# Conclusão

O teste automatizado executado com Robot Framework e SeleniumLibrary verificou o comportamento da tela de cadastro quando um e-mail inválido foi informado. O resultado esperado era que o sistema apresentasse uma mensagem informando que o e-mail era inválido. Porém, durante a execução, essa mensagem não foi encontrada na tela, fazendo com que o teste fosse reprovado. Essa falha deve ser registrada como evidência para indicar a necessidade de melhoria na validação de e-mail da interface.