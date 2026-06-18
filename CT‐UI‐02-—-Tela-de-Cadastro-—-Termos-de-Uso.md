## Relatório: Tela de Cadastro — Termos de Uso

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

**CT-01 — Cadastro sem aceitar os termos**

Resultado esperado: Cadastro bloqueado — sistema não deve permitir o envio sem aceitar os termos

Resultado obtido: Cadastro executado sem bloqueio — sistema permitiu o envio sem aceitar os termos

Status: Reprovado

<img width="897" height="593" alt="image" src="https://github.com/user-attachments/assets/ad678ad2-5d11-4549-bd81-dbcada0b357c" />

---

**CT-02 — Cadastro aceitando os termos**

Resultado esperado: Formulário enviado com sucesso

Resultado obtido: Formulário enviado com sucesso

Status: Aprovado

<img width="897" height="593" alt="image" src="https://github.com/user-attachments/assets/1149afbe-c56e-4aeb-ba88-9820ab403b80" />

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
robot test_termos.robot
```

## Evidências:

- CT-01 e CT-02 — Termos de uso:

<img width="897" height="593" alt="LUCAS" src="https://github.com/user-attachments/assets/6d4bc055-3e88-4515-90ae-42424e632c0c" />

<img width="897" height="593" alt="LUCAS 2" src="https://github.com/user-attachments/assets/19e815b8-eb28-4b74-8593-5b1e931637c0" />


### Conclusão

O CT-01 revelou um bug na tela de cadastro: o sistema permite o envio do formulário sem que o usuário aceite os termos de uso. O CT-02 confirmou o comportamento esperado quando os termos são aceitos. Recomenda-se implementar validação do checkbox de termos antes de permitir o envio do formulário.