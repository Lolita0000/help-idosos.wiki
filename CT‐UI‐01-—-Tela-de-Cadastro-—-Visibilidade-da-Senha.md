## Relatório: Tela de Cadastro

-Responsável: Letícia Rodrigues de Souza

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Local (localhost) |
| URL | http://localhost:5176 |
| Data de execução | 17/06/2026 |

### Casos de Teste e Evidências

**CT-01 — Cadastro com dados válidos**

Resultado esperado: Formulário enviado com sucesso

Resultado obtido: Formulário enviado com sucesso

Status: Aprovado

---

**CT-02 — Verificar visibilidade da senha**

Resultado esperado: Campo senha muda de `password` para `text` ao clicar no ícone

Resultado obtido: Campo permaneceu como `password` após clique

Status: Reprovado

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 1 | 1 |

### Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/Lolita0000/help-idosos/blob/tests/teste-final/frontend/tests/robot/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/Lolita0000/help-idosos/blob/tests/teste-final/frontend/tests/robot/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/Lolita0000/help-idosos/blob/tests/teste-final/frontend/tests/robot/output.xml) |

**Comando de execução utilizado**

```
robot test_registro.robot
```

## Evidências:

CT-01 e CT-02:

<img width="867" height="941" alt="4" src="https://github.com/user-attachments/assets/580b2e87-2eb1-446c-85dd-274dcf5ae588" />


### Conclusão

O CT-01 confirmou o comportamento esperado do formulário de cadastro, executando o fluxo completo com dados válidos. O CT-02 revelou um bug na interface: o ícone de visibilidade da senha não altera o tipo do campo de `password` para `text` ao ser clicado, indicando que a funcionalidade de mostrar/ocultar senha não está funcionando corretamente.