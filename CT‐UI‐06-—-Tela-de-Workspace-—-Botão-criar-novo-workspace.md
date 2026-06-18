## Relatório: Tela de Workspace — Botão criar novo workspace


-Responsável: Maria Sabrina Pinho dos Santos

### AINDA EM PRODUÇÃO: pagina teste 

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



## Evidências:



- CT-01 e CT-02 — Termos de uso:



[IMAGEM LOG.HTML]



### Conclusão



O CT-01 revelou um bug na tela de cadastro: o sistema permite o envio do formulário sem que o usuário aceite os termos de uso. O CT-02 confirmou o comportamento esperado quando os termos são aceitos. Recomenda-se implementar validação do checkbox de termos antes de permitir o envio do formulário.