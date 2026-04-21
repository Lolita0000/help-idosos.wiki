# Monitoramento: Rastreabilidade

**Projeto:** Elo de Cuidado
**Grupo:** 10 — UCB 2026

---

## 1. Introducao

Esta pagina apresenta a matriz de rastreabilidade do sistema Elo de Cuidado, relacionando os testes de aceite (T) e os testes de controle de falha (TF) com os requisitos funcionais (R) e os modos de falha (F) identificados na analise FMEA.

Estados dos testes:

| Estado | Significado |
|--------|-------------|
| P | Pendente |
| C | Em construcao |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Nao se aplica |

---

## 2. Indice de Requisitos

| Codigo | Requisito |
|--------|-----------|
| R1 | HU-01 — Criar workspace |
| R2 | HU-02 — Cadastrar e autenticar usuario |
| R3 | HU-03 — Entrar por convite |
| R4 | HU-04 — Registrar entrada no diario |
| R5 | HU-05 — Solicitar exclusao de dados (LGPD) |
| R6 | HU-06 — Editar registro |
| R7 | HU-07 — Excluir registro |
| R8 | HU-08 — Visualizar historico |
| R9 | HU-09 — Gerar PDF |
| R10 | HU-10 — Redefinir senha de membro |
| R11 | HU-11 — Registrar observacoes como sujeito |
| R12 | HU-12 — Criar workspace pessoal |

---

## 3. Indice de Modos de Falha

| Codigo | Modo de Falha | RPN |
|--------|---------------|-----|
| F1 | Token JWT nao validado | 81 |
| F2 | Cadastro com e-mail duplicado | 84 |
| F3 | Senha fraca aceita | 140 |
| F4 | Sessao nao encerrada apos logout | 128 |
| F5 | Dados de perfil sem confirmacao de senha | 84 |
| F6 | author_id incorreto | 72 |
| F7 | Categoria de entrada invalida | 54 |
| F8 | Historico exibe registros deletados | 42 |
| F9 | Filtro por categoria incorreto | 36 |
| F10 | AuditLog incompleto | 128 |
| F11 | PDF com dados de workspace errado | 54 |
| F12 | PDF bloqueia a interface | 100 |
| F13 | PDF gerado sem registros | 54 |
| F14 | Convite gerado por nao-admin | 72 |
| F15 | Perda de dados com reinicializacao Docker | 72 |
| F16 | Desempenho acima de 150ms | 96 |
| F17 | Incompatibilidade com Firefox ou Edge | 100 |
| F18 | Interface nao responsiva em dispositivos moveis | 84 |
| F19 | Mensagens de erro genericas | 75 |
| F20 | Tempo de carregamento inicial elevado | 60 |
| F21 | Acesso a workspace nao autorizado | 81 |
| F22 | Dados de saude expostos em logs | 120 |
| F23 | Transferencia para usuario invalido | 48 |
| F24 | Indisponibilidade acima do limite | 96 |
| F25 | Vazamento de memoria | 84 |
| F26 | Workspace sem sujeito acompanhado | 63 |
| F27 | Exclusao fisica em vez de logica | 96 |
| F28 | LGPD dados incompletos | 90 |
| F29 | Admin exclui conta sem transferir administracao | 96 |
| F30 | Link de redefinicao de senha reutilizado | 72 |
| F31 | Edicao por nao-autor | 81 |
| F32 | Edicao sem indicacao visual | 42 |
| F33 | Membro comum exclui registro alheio | 72 |
| F34 | Exclusao sem confirmacao | 42 |
| F35 | Timestamp manipulado pelo cliente | 96 |
| F36 | Sem bloqueio por forca bruta | 128 |
| F37 | Entradas do sujeito sem destaque visual | 30 |
| F38 | Workspace pessoal sem flag is_subject | 63 |
| F39 | Codigo de convite expirado aceito | 72 |
| F40 | Entrada com campos em branco | 84 |
| F41 | Membro removido acessa workspace | 81 |
| F42 | PDF com registros deletados | 63 |
| F43 | Escalabilidade insuficiente | 112 |
| F44 | Erro de validacao sem feedback | 72 |
| F45 | Backup automatico nao configurado | 135 |

---

## 4. Indice de Testes de Aceite

| Codigo | Descricao | Responsavel |
|--------|-----------|-------------|
| T1 | Criar workspace com dados validos | Pedro |
| T2 | Criar workspace sem sujeito acompanhado | Pedro |
| T3 | Cancelar criacao de workspace | Pedro |
| T4 | Workspace com nome duplicado permitido | Pedro |
| T5 | Criar workspace e ser definido como admin | Pedro |
| T6 | Cadastrar usuario com dados validos | Gabriel |
| T7 | Login com credenciais validas | Gabriel |
| T8 | Login com senha incorreta | Gabriel |
| T9 | Cadastro com campos em branco | Gabriel |
| T10 | Cadastro com senhas diferentes | Gabriel |
| T11 | Ingressar com codigo de convite valido | Anna |
| T12 | Ingressar com codigo de convite expirado | Anna |
| T13 | Ingressar com codigo de convite invalido | Anna |
| T14 | Tentar ingressar em workspace ja participante | Anna |
| T15 | Ingressar com campo de codigo em branco | Anna |
| T16 | Registrar entrada no diario com sucesso | Ana |
| T17 | Registrar entrada sem campos obrigatorios | Ana |
| T18 | Registro associado automaticamente ao autor | Ana |
| T19 | Registro com categoria selecionada | Ana |
| T20 | Registro aparece no historico apos criacao | Ana |
| T21 | Solicitar exclusao de dados com confirmacao | Flavio |
| T22 | Cancelar solicitacao de exclusao de dados | Flavio |
| T23 | Exclusao bloqueada para admin com membros | Flavio |
| T24 | Dados removidos completamente apos exclusao | Flavio |
| T25 | Sessao encerrada apos exclusao de dados | Flavio |
| T26 | Editar registro como autor com sucesso | Jair |
| T27 | Tentar editar registro de outro membro | Jair |
| T28 | Editar com campos obrigatorios vazios | Jair |
| T29 | Cancelar edicao sem salvar | Jair |
| T30 | Registro exibe indicacao de editado | Jair |
| T31 | Excluir registro como autor com sucesso | Derick |
| T32 | Excluir registro como administrador | Derick |
| T33 | Tentar excluir sem permissao | Derick |
| T34 | Cancelar exclusao no modal de confirmacao | Derick |
| T35 | Registro nao aparece no historico apos exclusao | Derick |
| T36 | Visualizar historico com registros | Leticia |
| T37 | Visualizar historico vazio | Leticia |
| T38 | Filtrar historico por categoria | Leticia |
| T39 | Filtrar historico por autor | Leticia |
| T40 | Tentar acessar historico sem pertencer ao workspace | Leticia |
| T41 | Gerar PDF com registros disponiveis | Maria Sabrina |
| T42 | Gerar PDF sem registros no workspace | Maria Sabrina |
| T43 | PDF gerado disponibilizado para download | Maria Sabrina |
| T44 | Interface nao trava durante geracao de PDF | Maria Sabrina |
| T45 | PDF nao inclui registros excluidos | Maria Sabrina |

---

## 5. Indice de Testes de Controle de Falha

| Codigo | Descricao | Responsavel |
|--------|-----------|-------------|
| TF1 | Validacao do Token JWT | Pedro |
| TF2 | Cadastro com e-mail duplicado | Pedro |
| TF3 | Senha fraca no cadastro | Pedro |
| TF4 | Token apos logout | Pedro |
| TF5 | Alteracao de dados sem confirmacao de senha | Pedro |
| TF6 | Autoria do registro | Gabriel |
| TF7 | Categoria invalida na entrada | Gabriel |
| TF8 | Registros deletados no historico | Gabriel |
| TF9 | Filtro por categoria | Gabriel |
| TF10 | Registro no AuditLog | Gabriel |
| TF11 | PDF com dados do workspace correto | Anna |
| TF12 | Geracao assincrona de PDF | Anna |
| TF13 | PDF sem registros no periodo | Anna |
| TF14 | Convite por nao-admin | Anna |
| TF15 | Persistencia apos reinicializacao Docker | Anna |
| TF16 | Desempenho das operacoes principais | Ana |
| TF17 | Compatibilidade entre navegadores | Ana |
| TF18 | Responsividade em dispositivos moveis | Ana |
| TF19 | Mensagens de erro ao usuario | Ana |
| TF20 | Tempo de carregamento inicial | Ana |
| TF21 | Acesso a workspace nao autorizado | Flavio |
| TF22 | Dados sensiveis em logs | Flavio |
| TF23 | Transferencia para usuario invalido | Flavio |
| TF24 | Monitoramento de disponibilidade | Flavio |
| TF25 | Vazamento de memoria | Flavio |
| TF26 | Workspace sem sujeito acompanhado | Jair |
| TF27 | Exclusao logica de registros | Jair |
| TF28 | Exclusao completa de dados LGPD | Jair |
| TF29 | Bloqueio para admin com membros ativos | Jair |
| TF30 | Link de redefinicao de senha | Jair |
| TF31 | Edicao por nao-autor | Derick |
| TF32 | Indicacao visual de edicao | Derick |
| TF33 | Exclusao por membro sem permissao | Derick |
| TF34 | Confirmacao antes da exclusao | Derick |
| TF35 | Timestamp gerado pelo servidor | Derick |
| TF36 | Bloqueio por forca bruta | Leticia |
| TF37 | Destaque visual de entradas do sujeito | Leticia |
| TF38 | Workspace pessoal com flag is_subject | Leticia |
| TF39 | Codigo de convite expirado | Leticia |
| TF40 | Entrada com campos em branco | Leticia |
| TF41 | Acesso de membro removido | Maria Sabrina |
| TF42 | PDF sem registros deletados | Maria Sabrina |
| TF43 | Carga com 1000 usuarios simultaneos | Maria Sabrina |
| TF44 | Feedback de erro de validacao | Maria Sabrina |
| TF45 | Backup automatico do banco de dados | Maria Sabrina |

---

## 6. Matriz de Rastreabilidade — Testes de Aceite x Requisitos

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 |
|-------|----|----|----|----|----|----|----|----|----|----|-----|-----|
| T1 | P | - | - | - | - | - | - | - | - | - | - | - |
| T2 | P | - | - | - | - | - | - | - | - | - | - | - |
| T3 | P | - | - | - | - | - | - | - | - | - | - | - |
| T4 | P | - | - | - | - | - | - | - | - | - | - | - |
| T5 | P | - | - | - | - | - | - | - | - | - | - | - |
| T6 | - | P | - | - | - | - | - | - | - | - | - | - |
| T7 | - | P | - | - | - | - | - | - | - | - | - | - |
| T8 | - | P | - | - | - | - | - | - | - | - | - | - |
| T9 | - | P | - | - | - | - | - | - | - | - | - | - |
| T10 | - | P | - | - | - | - | - | - | - | - | - | - |
| T11 | - | - | P | - | - | - | - | - | - | - | - | - |
| T12 | - | - | P | - | - | - | - | - | - | - | - | - |
| T13 | - | - | P | - | - | - | - | - | - | - | - | - |
| T14 | - | - | P | - | - | - | - | - | - | - | - | - |
| T15 | - | - | P | - | - | - | - | - | - | - | - | - |
| T16 | - | - | - | P | - | - | - | - | - | - | - | - |
| T17 | - | - | - | P | - | - | - | - | - | - | - | - |
| T18 | - | - | - | P | - | - | - | - | - | - | - | - |
| T19 | - | - | - | P | - | - | - | - | - | - | - | - |
| T20 | - | - | - | P | - | - | - | - | - | - | - | - |
| T21 | - | - | - | - | P | - | - | - | - | - | - | - |
| T22 | - | - | - | - | P | - | - | - | - | - | - | - |
| T23 | - | - | - | - | P | - | - | - | - | - | - | - |
| T24 | - | - | - | - | P | - | - | - | - | - | - | - |
| T25 | - | - | - | - | P | - | - | - | - | - | - | - |
| T26 | - | - | - | - | - | P | - | - | - | - | - | - |
| T27 | - | - | - | - | - | P | - | - | - | - | - | - |
| T28 | - | - | - | - | - | P | - | - | - | - | - | - |
| T29 | - | - | - | - | - | P | - | - | - | - | - | - |
| T30 | - | - | - | - | - | P | - | - | - | - | - | - |
| T31 | - | - | - | - | - | - | P | - | - | - | - | - |
| T32 | - | - | - | - | - | - | P | - | - | - | - | - |
| T33 | - | - | - | - | - | - | P | - | - | - | - | - |
| T34 | - | - | - | - | - | - | P | - | - | - | - | - |
| T35 | - | - | - | - | - | - | P | - | - | - | - | - |
| T36 | - | - | - | - | - | - | - | P | - | - | - | - |
| T37 | - | - | - | - | - | - | - | P | - | - | - | - |
| T38 | - | - | - | - | - | - | - | P | - | - | - | - |
| T39 | - | - | - | - | - | - | - | P | - | - | - | - |
| T40 | - | - | - | - | - | - | - | P | - | - | - | - |
| T41 | - | - | - | - | - | - | - | - | P | - | - | - |
| T42 | - | - | - | - | - | - | - | - | P | - | - | - |
| T43 | - | - | - | - | - | - | - | - | P | - | - | - |
| T44 | - | - | - | - | - | - | - | - | P | - | - | - |
| T45 | - | - | - | - | - | - | - | - | P | - | - | - |

---

## 7. Matriz de Rastreabilidade — Testes de Controle x Modos de Falha

| Teste | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 | F26 | F27 | F28 | F29 | F30 | F31 | F32 | F33 | F34 | F35 | F36 | F37 | F38 | F39 | F40 | F41 | F42 | F43 | F44 | F45 |
|-------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| TF1 | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF4 | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF6 | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF7 | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF8 | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF9 | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF10 | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF11 | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF12 | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF13 | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF14 | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF15 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF17 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF18 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF19 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF20 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF21 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF22 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF23 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF24 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF25 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF26 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF27 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF28 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF29 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF30 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF31 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF32 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF33 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| TF34 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - |
| TF35 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - |
| TF36 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - |
| TF37 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - |
| TF38 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - |
| TF39 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF40 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - |
| TF41 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| TF42 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - |
| TF43 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - |
| TF44 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| TF45 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |

---

## 8. Referencias

- CARPINETTI, Luiz Cesar Ribeiro. Gestao da qualidade. Sao Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F.; PEZZATTO, Alan T. Sistema de controle da qualidade. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.
- Documento de Requisitos de Software — Elo de Cuidado, v2.0, 18/04/2026, Grupo 10, UCB.
- Documento de Arquitetura de Software — Elo de Cuidado, v1.1, 27/03/2026, Grupo 10, UCB.
