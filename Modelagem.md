# Modelagem
**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026
---
## 1. Introdução
Esta página centraliza os links para todas as páginas de modelagem de casos de teste do sistema Elo de Cuidado.
Os casos de teste foram modelados utilizando três técnicas de teste de caixa preta:
| Técnica | Sigla | Descrição |
|---------|-------|-----------|
| Partição de Equivalência | PE | Divide os dados em classes válidas e inválidas |
| Análise de Valor de Borda | AVB | Testa os valores nos limites das partições |
| Tabela de Decisão | TD | Mapeia combinações de condições e ações esperadas |
Cada integrante é responsável por 6 casos de teste (2 por técnica), totalizando 54 casos no total. 
---
## 2. Páginas de Modelagem por Tipo de Teste

## 2. Páginas de Modelagem por Tipo de Teste

### Partição de Equivalência

| ID | Nome |
|----|------|
| [CT‐PE‐01](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9001-%E2%80%94-Login-com-credenciais-v%C3%A1lidas-e-inv%C3%A1lidas) | Login com credenciais válidas e inválidas |
| [CT‐PE‐02](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9002-%E2%80%94-Cadastro-com-senha-fraca-e-senha-forte) | Cadastro com senha fraca e senha forte |
| [CT‐PE‐03](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9003-%E2%80%94-Registro-de-entrada-com-categoria-v%C3%A1lida-e-inv%C3%A1lida) | Registro de entrada com categoria válida e inválida |
| [CT‐PE‐04](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9004-%E2%80%94-Filtragem-do-hist%C3%B3rico-por-categoria) | Filtragem do histórico por categoria |
| [CT‐PE‐05](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9005-%E2%80%94-Ingresso-com-c%C3%B3digo-de-convite-v%C3%A1lido-e-inv%C3%A1lido) | Ingresso com código de convite válido e inválido |
| [CT‐PE‐06](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9006-%E2%80%94-Gera%C3%A7%C3%A3o-de-PDF-com-e-sem-registros) | Geração de PDF com e sem registros |
| [CT‐PE‐07](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9007-%E2%80%94-Tempo-de-resposta-dentro-e-fora-do-limite) | Tempo de resposta dentro e fora do limite |
| [CT‐PE‐08](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9008-%E2%80%94-Interface-em-diferentes-resolu%C3%A7%C3%B5es-de-tela) | Interface em diferentes resoluções de tela |
| [CT‐PE‐09](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9009-%E2%80%94-Acesso-ao-workspace-por-membro-e-n%C3%A3o-membro) | Acesso ao workspace por membro e não membro |
| [CT‐PE‐10](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9010-%E2%80%94-Solicita%C3%A7%C3%A3o-de-exclus%C3%A3o-de-conta-por-admin-e-membro) | Solicitação de exclusão de conta por admin e membro |
| [CT‐PE‐11](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9011-%E2%80%94-Cria%C3%A7%C3%A3o-de-workspace-com-dados-v%C3%A1lidos-e-inv%C3%A1lidos) | Criação de workspace com dados válidos e inválidos |
| [CT‐PE‐12](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9012-%E2%80%94-Exclus%C3%A3o-logica-e-f%C3%ADsica-de-registros) | Exclusão lógica e física de registros |
| [CT‐PE‐13](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9013-%E2%80%94-Edi%C3%A7%C3%A3o-de-registro-pelo-autor-e-por-n%C3%A3o-autor) | Edição de registro pelo autor e por não autor |
| [CT‐PE‐14](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9014-%E2%80%94-Exclus%C3%A3o-de-registro-por-autor-admin-e-membro) | Exclusão de registro por autor admin e membro |
| [CT‐PE‐15](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9015-%E2%80%94-Visualiza%C3%A7%C3%A3o-do-hist%C3%B3rico-com-e-sem-registros) | Visualização do histórico com e sem registros |
| [CT‐PE‐16](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9016-%E2%80%94-Ingresso-com-convite-v%C3%A1lido-expirado-e-inv%C3%A1lido) | Ingresso com convite válido expirado e inválido |
| [CT‐PE‐17](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9017-%E2%80%94-Gera%C3%A7%C3%A3o-de-PDF-com-usu%C3%A1rio-autorizado-e-n%C3%A3o-autorizado) | Geração de PDF com usuário autorizado e não autorizado |
| [CT‐PE‐18](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90PE%E2%80%9018-%E2%80%94-PDF-com-registros-ativos-e-registros-deletados) | PDF com registros ativos e registros deletados |

---

### Análise de Valor de Borda

| ID | Nome |
|----|------|
| [CT‐AVB‐01](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9001-%E2%80%94-Tamanho-m%C3%ADnimo-e-m%C3%A1ximo-da-senha) | Tamanho mínimo e máximo da senha |
| [CT‐AVB‐02](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9002-%E2%80%94-Tentativas-de-login-antes-do-bloqueio) | Tentativas de login antes do bloqueio |
| [CT‐AVB‐03](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9003-%E2%80%94-Tamanho-do-campo-descri%C3%A7%C3%A3o-da-entrada) | Tamanho do campo descrição da entrada |
| [CT‐AVB‐04](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9004-%E2%80%94-Limite-de-registros-exibidos-no-hist%C3%B3rico) | Limite de registros exibidos no histórico |
| [CT‐AVB‐05](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9005-%E2%80%94-Tempo-de-expira%C3%A7%C3%A3o-do-c%C3%B3digo-de-convite) | Tempo de expiração do código de convite |
| [CT‐AVB‐06](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9006-%E2%80%94-Tempo-de-gera%C3%A7%C3%A3o-do-relat%C3%B3rio-PDF) | Tempo de geração do relatório PDF |
| [CT‐AVB‐07](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9007-%E2%80%94-Limite-de-150ms-no-tempo-de-resposta) | Limite de 150ms no tempo de resposta |
| [CT‐AVB‐08](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9008-%E2%80%94-Resolu%C3%A7%C3%B5es-de-tela-nos-limites-de-responsividade) | Resoluções de tela nos limites de responsividade |
| [CT‐AVB‐09](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9009-%E2%80%94-Limite-de-membros-por-workspace) | Limite de membros por workspace |
| [CT‐AVB‐10](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9010-%E2%80%94-Tempo-de-indisponibilidade-do-sistema) | Tempo de indisponibilidade do sistema |
| [CT‐AVB‐11](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9011-%E2%80%94-Tamanho-do-nome-do-workspace) | Tamanho do nome do workspace |
| [CT‐AVB‐12](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9012-%E2%80%94-Prazo-de-validade-do-link-de-redefini%C3%A7%C3%A3o-de-senha) | Prazo de validade do link de redefinição de senha |
| [CT‐AVB‐13](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9013-%E2%80%94-Tamanho-m%C3%A1ximo-do-conte%C3%BAdo-editado) | Tamanho máximo do conteúdo editado |
| [CT‐AVB‐14](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9014-%E2%80%94-Verifica%C3%A7%C3%A3o-do-timestamp-gerado-pelo-servidor) | Verificação do timestamp gerado pelo servidor |
| [CT‐AVB‐15](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9015-%E2%80%94-Limite-de-tentativas-antes-do-bloqueio-por-for%C3%A7a-bruta) | Limite de tentativas antes do bloqueio por força bruta |
| [CT‐AVB‐16](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9016-%E2%80%94-Tamanho-e-formato-do-c%C3%B3digo-de-convite) | Tamanho e formato do código de convite |
| [CT‐AVB‐17](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9017-%E2%80%94-Limite-de-registros-no-relat%C3%B3rio-PDF) | Limite de registros no relatório PDF |
| [CT‐AVB‐18](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90AVB%E2%80%9018-%E2%80%94-Tempo-m%C3%A1ximo-de-gera%C3%A7%C3%A3o-do-PDF) | Tempo máximo de geração do PDF |

---

### Tabela de Decisão

| ID | Nome |
|----|------|
| [CT‐TD‐01](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9001-%E2%80%94-Combina%C3%A7%C3%B5es-de-e%E2%80%90mail-e-senha-no-login) | Combinações de e‐mail e senha no login |
| [CT‐TD‐02](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9002-%E2%80%94-Combina%C3%A7%C3%B5es-de-campos-no-cadastro) | Combinações de campos no cadastro |
| [CT‐TD‐03](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9003-%E2%80%94-Combina%C3%A7%C3%B5es-de-campos-obrigat%C3%B3rios-na-entrada) | Combinações de campos obrigatórios na entrada |
| [CT‐TD‐04](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9004-%E2%80%94-Permiss%C3%B5es-de-edi%C3%A7%C3%A3o-por-tipo-de-usu%C3%A1rio) | Permissões de edição por tipo de usuário |
| [CT‐TD‐05](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9005-%E2%80%94-Combina%C3%A7%C3%B5es-de-validade-do-c%C3%B3digo-de-convite) | Combinações de validade do código de convite |
| [CT‐TD‐06](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9006-%E2%80%94-Combina%C3%A7%C3%B5es-de-filtros-na-gera%C3%A7%C3%A3o-de-PDF) | Combinações de filtros na geração de PDF |
| [CT‐TD‐07](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9007-%E2%80%94-Compatibilidade-por-navegador-e-funcionalidade) | Compatibilidade por navegador e funcionalidade |
| [CT‐TD‐08](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9008-%E2%80%94-Mensagens-de-erro-por-tipo-de-falha) | Mensagens de erro por tipo de falha |
| [CT‐TD‐09](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9009-%E2%80%94-Combina%C3%A7%C3%B5es-de-papel-e-permiss%C3%A3o-de-acesso) | Combinações de papel e permissão de acesso |
| [CT‐TD‐10](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9010-%E2%80%94-Combina%C3%A7%C3%B5es-de-condi%C3%A7%C3%B5es-para-exclus%C3%A3o-de-conta) | Combinações de condições para exclusão de conta |
| [CT‐TD‐11](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9011-%E2%80%94-Combina%C3%A7%C3%B5es-de-campos-na-cria%C3%A7%C3%A3o-de-workspace) | Combinações de campos na criação de workspace |
| [CT‐TD‐12](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9012-%E2%80%94-Combina%C3%A7%C3%B5es-de-papel-na-exclus%C3%A3o-de-conta-LGPD) | Combinações de papel na exclusão de conta LGPD |
| [CT‐TD‐13](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9013-%E2%80%94-Combina%C3%A7%C3%B5es-de-autor-e-permiss%C3%A3o-de-edi%C3%A7%C3%A3o) | Combinações de autor e permissão de edição |
| [CT‐TD‐14](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9014-%E2%80%94-Combina%C3%A7%C3%B5es-de-papel-e-permiss%C3%A3o-de-exclus%C3%A3o) | Combinações de papel e permissão de exclusão |
| [CT‐TD‐15](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9015-%E2%80%94-Combina%C3%A7%C3%B5es-de-filtros-no-hist%C3%B3rico) | Combinações de filtros no histórico |
| [CT‐TD‐16](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9016-%E2%80%94-Combina%C3%A7%C3%B5es-de-estado-do-convite-e-resultado) | Combinações de estado do convite e resultado |
| [CT‐TD‐17](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9017-%E2%80%94-Combina%C3%A7%C3%B5es-de-acesso-de-membro-removido) | Combinações de acesso de membro removido |
| [CT‐TD‐18](https://github.com/Lolita0000/help-idosos/wiki/CT%E2%80%90TD%E2%80%9018-%E2%80%94-Combina%C3%A7%C3%B5es-de-carga-e-desempenho-do-sistema) | Combinações de carga e desempenho do sistema |
---
## 3. Resumo por Técnica
| Técnica | Quantidade | IDs |
|---------|-----------|-----|
| Partição de Equivalência | 18 | CT-PE-01 a CT-PE-18 |
| Análise de Valor de Borda | 18 | CT-AVB-01 a CT-AVB-18 |
| Tabela de Decisão | 18 | CT-TD-01 a CT-TD-18 |
| Total | 54 | — |
---
## 4. Resumo por Estado
| Estado | Quantidade |
|--------|-----------|
| P — Pendente | 54 |
---
## 5. Referências
- CARPINETTI, Luiz Cesar Ribeiro. Gestão da qualidade. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Lígia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software - Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software - Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.