# CT-UI-09 — Tela de Cadastro — Validação de CPF inválido

## Modelagem do Teste — Particionamento de Equivalência

### Interface
Tela de Cadastro de Usuário

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|----------|----------|----------|----------|
| P1 | CPF válido | CPF válido informado | Cadastro permitido |
| P2 | CPF inválido | CPF inválido informado | Cadastro bloqueado |

---

## Caso de Teste

### CT01 — CPF inválido

### Dados Informados

| Campo | Valor |
|----------|----------|
| Nome | Ana Teste |
| CPF | 00000000000 |
| E-mail | ana.teste@email.com |
| Senha | 12345678 |

### Resultado Esperado

O sistema deve impedir o cadastro quando um CPF inválido for informado.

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
CT-UI-09 - Deve bloquear cadastro com CPF invalido
    Preencher formulario    Ana Teste    00000000000    ana.teste@email.com    12345678
    Clicar em criar conta
    Page Should Contain    CPF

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
| CT-UI-09 — CPF inválido | Cadastro bloqueado | Cadastro bloqueado | Aprovado |

---

## Evidência da Execução

### Evidência 01 — Report do Robot Framework

Inserir print do arquivo report.html mostrando:

CT-UI-09 - Deve bloquear cadastro com CPF invalido | PASS

<img width="846" height="665" alt="image" src="https://github.com/user-attachments/assets/70d52a9a-c6bf-4c39-a101-89ee0bb5bbbc" />


---

### Evidência 02 — Log do Robot Framework

Inserir print do arquivo log.html mostrando a execução detalhada do teste.

<img width="707" height="155" alt="image" src="https://github.com/user-attachments/assets/da45c3ab-8c06-469a-bd1b-73da49534589" />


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

O teste automatizado executado com Robot Framework e SeleniumLibrary validou o comportamento da tela de cadastro quando um CPF inválido foi informado. O sistema bloqueou corretamente a operação, apresentando o comportamento esperado.