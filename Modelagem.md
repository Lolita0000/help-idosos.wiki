# Modelagem
**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026
---
## 1. Introducao
Esta pagina centraliza os links para todas as paginas de modelagem de casos de teste do sistema Elo de Cuidado.
Os casos de teste foram modelados utilizando tres tecnicas de teste de caixa preta:
| Tecnica | Sigla | Descricao |
|---------|-------|-----------|
| Particao de Equivalencia | PE | Divide os dados em classes validas e invalidas |
| Analise de Valor de Borda | AVB | Testa os valores nos limites das particoes |
| Tabela de Decisao | TD | Mapeia combinacoes de condicoes e acoes esperadas |
Cada integrante e responsavel por 6 casos de teste (2 por tecnica), totalizando 54 casos no total.
---
## 2. Paginas de Modelagem por Integrante
| Integrante | Casos de Teste |
|------------|---------------|
| Pedro Antonio Aires Coelho | [CT-PE-01](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-01-%E2%80%94-Login-com-credenciais-validas-e-invalidas) · [CT-PE-02](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-02-%E2%80%94-Cadastro-com-senha-fraca-e-senha-forte) · [CT-AVB-01](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-01-%E2%80%94-Tamanho-minimo-e-maximo-da-senha) · [CT-AVB-02](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-02-%E2%80%94-Tentativas-de-login-antes-do-bloqueio) · [CT-TD-01](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-01-%E2%80%94-Combinacoes-de-e-mail-e-senha-no-login) · [CT-TD-02](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-02-%E2%80%94-Combinacoes-de-campos-no-cadastro) |
| Gabriel Eduardo Barbosa da Silva | [CT-PE-03](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-03-%E2%80%94-Registro-de-entrada-com-categoria-valida-e-invalida) · [CT-PE-04](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-04-%E2%80%94-Filtragem-do-historico-por-categoria) · [CT-AVB-03](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-03-%E2%80%94-Tamanho-do-campo-descricao-da-entrada) · [CT-AVB-04](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-04-%E2%80%94-Limite-de-registros-exibidos-no-historico) · [CT-TD-03](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-03-%E2%80%94-Combinacoes-de-campos-obrigatorios-na-entrada) · [CT-TD-04](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-04-%E2%80%94-Permissoes-de-edicao-por-tipo-de-usuario) |
| Anna Julia Curcio Marques | [CT-PE-05](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-05-%E2%80%94-Ingresso-com-codigo-de-convite-valido-e-invalido) · [CT-PE-06](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-06-%E2%80%94-Geracao-de-PDF-com-e-sem-registros) · [CT-AVB-05](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-05-%E2%80%94-Tempo-de-expiracao-do-codigo-de-convite) · [CT-AVB-06](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-06-%E2%80%94-Tempo-de-geracao-do-relatorio-PDF) · [CT-TD-05](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-05-%E2%80%94-Combinacoes-de-validade-do-codigo-de-convite) · [CT-TD-06](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-06-%E2%80%94-Combinacoes-de-filtros-na-geracao-de-PDF) |
| Ana Luiza Rodrigues Machado | [CT-PE-07](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-07-%E2%80%94-Tempo-de-resposta-dentro-e-fora-do-limite) · [CT-PE-08](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-08-%E2%80%94-Interface-em-diferentes-resolucoes-de-tela) · [CT-AVB-07](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-07-%E2%80%94-Limite-de-150ms-no-tempo-de-resposta) · [CT-AVB-08](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-08-%E2%80%94-Resolucoes-de-tela-nos-limites-de-responsividade) · [CT-TD-07](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-07-%E2%80%94-Compatibilidade-por-navegador-e-funcionalidade) · [CT-TD-08](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-08-%E2%80%94-Mensagens-de-erro-por-tipo-de-falha) |
| Flavio Oliveira Morais Leite | [CT-PE-09](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-09-%E2%80%94-Acesso-ao-workspace-por-membro-e-nao-membro) · [CT-PE-10](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-10-%E2%80%94-Solicitacao-de-exclusao-de-conta-por-admin-e-membro) · [CT-AVB-09](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-09-%E2%80%94-Limite-de-membros-por-workspace) · [CT-AVB-10](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-10-%E2%80%94-Tempo-de-indisponibilidade-do-sistema) · [CT-TD-09](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-09-%E2%80%94-Combinacoes-de-papel-e-permissao-de-acesso) · [CT-TD-10](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-10-%E2%80%94-Combinacoes-de-condicoes-para-exclusao-de-conta) |
| Jair Ramos Santos | [CT-PE-11](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-11-%E2%80%94-Criacao-de-workspace-com-dados-validos-e-invalidos) · [CT-PE-12](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-12-%E2%80%94-Exclusao-logica-e-fisica-de-registros) · [CT-AVB-11](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-11-%E2%80%94-Tamanho-do-nome-do-workspace) · [CT-AVB-12](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-12-%E2%80%94-Prazo-de-validade-do-link-de-redefinicao-de-senha) · [CT-TD-11](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-11-%E2%80%94-Combinacoes-de-campos-na-criacao-de-workspace) · [CT-TD-12](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-12-%E2%80%94-Combinacoes-de-papel-na-exclusao-de-conta-LGPD) |
| Derick Rangel Cordeiro de Oliveira | [CT-PE-13](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-13-%E2%80%94-Edicao-de-registro-pelo-autor-e-por-nao-autor) · [CT-PE-14](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-14-%E2%80%94-Exclusao-de-registro-por-autor-admin-e-membro) · [CT-AVB-13](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-13-%E2%80%94-Tamanho-maximo-do-conteudo-editado) · [CT-AVB-14](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-14-%E2%80%94-Tempo-de-registro-do-timestamp-no-servidor) · [CT-TD-13](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-13-%E2%80%94-Combinacoes-de-autor-e-permissao-de-edicao) · [CT-TD-14](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-14-%E2%80%94-Combinacoes-de-papel-e-permissao-de-exclusao) |
| Leticia Rodrigues de Souza | [CT-PE-15](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-15-%E2%80%94-Visualizacao-do-historico-com-e-sem-registros) · [CT-PE-16](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-16-%E2%80%94-Ingresso-com-convite-valido-expirado-e-invalido) · [CT-AVB-15](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-15-%E2%80%94-Limite-de-tentativas-antes-do-bloqueio-por-forca-bruta) · [CT-AVB-16](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-16-%E2%80%94-Tamanho-e-formato-do-codigo-de-convite) · [CT-TD-15](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-15-%E2%80%94-Combinacoes-de-filtros-no-historico) · [CT-TD-16](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-16-%E2%80%94-Combinacoes-de-estado-do-convite-e-resultado) |
| Maria Sabrina Pinho dos Santos | [CT-PE-17](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-17-%E2%80%94-Geracao-de-PDF-com-usuario-autorizado-e-nao-autorizado) · [CT-PE-18](https://github.com/Lolita0000/help-idosos/wiki/CT-PE-18-%E2%80%94-PDF-com-registros-ativos-e-registros-deletados) · [CT-AVB-17](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-17-%E2%80%94-Limite-de-registros-no-relatorio-PDF) · [CT-AVB-18](https://github.com/Lolita0000/help-idosos/wiki/CT-AVB-18-%E2%80%94-Tempo-maximo-de-geracao-do-PDF) · [CT-TD-17](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-17-%E2%80%94-Combinacoes-de-acesso-de-membro-removido) · [CT-TD-18](https://github.com/Lolita0000/help-idosos/wiki/CT-TD-18-%E2%80%94-Combinacoes-de-carga-e-desempenho-do-sistema) |
---
## 3. Resumo por Tecnica
| Tecnica | Quantidade | IDs |
|---------|-----------|-----|
| Particao de Equivalencia | 18 | CT-PE-01 a CT-PE-18 |
| Analise de Valor de Borda | 18 | CT-AVB-01 a CT-AVB-18 |
| Tabela de Decisao | 18 | CT-TD-01 a CT-TD-18 |
| Total | 54 | — |
---
## 4. Resumo por Estado
| Estado | Quantidade |
|--------|-----------|
| P — Pendente | 54 |
---
## 5. Referencias
- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software - Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software - Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.