<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/letic/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/letic/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:white;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#2E75B6;
	mso-pattern:black none;
	white-space:normal;}
.xl64
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#EBF3FB;
	mso-pattern:black none;
	white-space:normal;}
.xl65
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid black;
	background:#EBF3FB;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{color:black;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#EBF3FB;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{color:#375623;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#C6EFCE;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid black;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{color:black;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:#9C5700;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#FFEB9C;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{color:white;
	font-size:13.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:1.0pt solid black;
	background:#1F3864;
	mso-pattern:black none;}
-->
</style>
</head>

<body link=blue vlink=purple>


FMEA – Análise dos Modos de Falha e seus Efeitos  \|    Elo de Cuidado – Grupo 10 / UCB 2026
--
Nº | Função /   Processo | Modo de Falha   Potencial | Efeito(s)   Potencial(is) da Falha | Causa(s)   Potencial(is) | Controles   Atuais de Prevenção | Controles   Atuais de Detecção | S     Severidade     (1-10) | O     Ocorrência     (1-10) | D     Detecção     (1-10) | RPN     (S×O×D) | Classificação     do Risco | Ação   Recomendada | Responsável | Prazo | RPN     Após Ação | HU / RN   Referência
1 | Autenticação   de Usuário (HU-02) | Usuário   acessa sistema sem credenciais válidas / token expirado não rejeitado | Acesso   indevido a dados sensíveis de saúde; violação de privacidade (LGPD) | Validação   ausente ou falha na verificação do JWT; sessão não encerrada após expiração | Autenticação   JWT obrigatória (RNF-003); bcrypt nas senhas | Testes   manuais de acesso sem login; revisão de endpoints (RNF-002) | 9 | 3 | 3 | 81 | MÉDIO | Implementar   middleware de validação JWT em todas as rotas protegidas; configurar TTL do   token; testes automatizados de segurança | Dev   Back-end | Sprint   1 | 27 | HU-02   \| RN-013 \| RNF-002 \| RNF-003
2 | Autenticação   de Usuário (HU-02) | Ausência   de bloqueio após múltiplas tentativas de login incorretas | Ataque   de força bruta; comprometimento de contas de cuidadores | Lógica   de bloqueio não implementada no back-end | Documentado   no Cenário 3 da HU-02 (bloqueio 15 min após 5 tentativas) | Testes   manuais de tentativas repetidas | 8 | 4 | 4 | 128 | ALTO | Implementar   contador de tentativas falhas com bloqueio temporário (15 min); logar evento   no AuditLog | Dev   Back-end | Sprint   1 | 32 | HU-02   \| RNF-003
3 | Criação   de Workspace (HU-01) | Workspace   criado sem sujeito acompanhado definido | Workspace   inconsistente; impossibilidade de registrar entradas vinculadas ao sujeito | Validação   de campos obrigatórios ausente no front-end ou back-end | Cenário   3 HU-01 prevê bloqueio com destaque de campo; RN-002 | Testes   de formulário com campos em branco | 7 | 3 | 3 | 63 | MÉDIO | Validação   client-side e server-side do campo 'sujeito'; flag is_subject obrigatória na   criação | Dev   Full-stack | Sprint   1 | 21 | HU-01   \| RN-001 \| RN-002
4 | Ingresso   por Convite (HU-03) | Código   de convite expirado ou inválido é aceito pelo sistema | Ingresso   não autorizado ao workspace; comprometimento de dados de saúde | Ausência   de verificação do campo expires_at antes de adicionar membro | RN-004:   expiração de 24h; RN-005: reutilização proibida | Testes   com códigos expirados e inexistentes (Cenários 2 e 3 HU-03) | 8 | 3 | 3 | 72 | MÉDIO | Verificar   expires_at no servidor antes de qualquer inclusão; invalidar código após uso;   retornar mensagens de erro específicas | Dev   Back-end | Sprint   2 | 24 | HU-03   \| RN-004 \| RN-005
5 | Registro   de Entrada no Diário (HU-04) | Entrada   salva com campos obrigatórios em branco (título/descrição) | Histórico   de saúde incompleto; dificuldade de interpretação clínica | Falta   de validação server-side; dependência exclusiva do front-end | Cenário   2 HU-04 prevê bloqueio e destaque de campos | Testes   de submissão com campos vazios | 7 | 4 | 3 | 84 | MÉDIO | Validação   obrigatória no back-end independente do front-end; retornar HTTP 400 com   detalhes | Dev   Back-end | Sprint   2 | 28 | HU-04   \| RN-013
6 | Registro   de Entrada no Diário (HU-04) | Registro   associado ao autor errado (author_id incorreto) | Perda   de rastreabilidade; auditoria comprometida; responsabilização incorreta | Extração   do author_id do payload em vez do token JWT autenticado | Token   JWT como única fonte de identidade do autor | Revisão   de código; testes de autoria | 9 | 2 | 4 | 72 | MÉDIO | Extrair   author_id exclusivamente do contexto de autenticação (claims do JWT); proibir   envio de author_id pelo cliente | Dev   Back-end | Sprint   2 | 18 | HU-04   \| RN-010
7 | Edição   de Registro (HU-06) | Membro   não-autor consegue editar registro de outro usuário | Adulteração   do histórico de saúde; violação de integridade dos dados | Verificação   de autoridade ausente ou bypassável no endpoint de edição | RN-008:   apenas autor pode editar; RoleGuard no front-end | Testes   manuais via Swagger sem token do autor (Cenário 2 HU-06) | 9 | 3 | 3 | 81 | MÉDIO | Verificação   server-side do author_id vs. usuário autenticado; retornar HTTP 403;   registrar tentativa no AuditLog | Dev   Back-end | Sprint   2 | 27 | HU-06   \| RN-008 \| RN-010
8 | Exclusão   de Registro (HU-07) | Registro   excluído fisicamente em vez de receber status 'deleted' | Perda   irreversível de dados de auditoria; não conformidade com RN-006 | Implementação   de DELETE físico no repositório em vez de UPDATE de status | RN-006:   exclusão lógica obrigatória; documentação de arquitetura | Verificação   direta no banco após exclusão | 8 | 3 | 4 | 96 | MÉDIO | Implementar   soft-delete via UPDATE status='deleted' + deleted_at; proibir DELETE físico   na camada de repositório | Dev   Back-end | Sprint   2 | 24 | HU-07   \| RN-006 \| RN-007 \| RN-010
9 | Exclusão   de Registro (HU-07) | Membro   comum exclui registro de outro usuário sem ser administrador | Comprometimento   do histórico colaborativo; perda de informações de saúde | Ausência   de verificação de papel (role) no endpoint de exclusão | RN-007:   apenas autor ou admin podem excluir; RoleGuard | Testes   com membro comum tentando excluir registro alheio | 8 | 3 | 3 | 72 | MÉDIO | Verificação   dupla server-side: author_id = usuário autenticado OR role = ADMIN; retornar   HTTP 403 | Dev   Back-end | Sprint   3 | 24 | HU-07   \| RN-007
10 | Registro   de Auditoria (RN-010) | Ação   sensível (edição/exclusão) não registrada no AuditLog | Perda   de rastreabilidade; não conformidade legal; impossibilidade de investigação   de incidentes | Chamada   ao AuditLog omitida na camada de serviço; falha de transação | RN-010:   100% das ações sensíveis devem ser registradas; RNF-006 | Verificação   direta na tabela AuditLog após ações (critério RNF-006: 100%) | 8 | 4 | 4 | 128 | ALTO | Implementar   registro de auditoria como parte da mesma transação da ação; usar padrão de   interceptor/decorator na camada de serviço | Dev   Back-end | Sprint   2 | 32 | RN-010   \| RNF-006 \| HU-06 \| HU-07
11 | Geração   de Relatório PDF (HU-09) | PDF   gerado com dados incorretos ou de workspace incorreto | Compartilhamento   de informações erradas com profissional de saúde; risco clínico | Ausência   de validação de vínculo do usuário ao workspace antes de gerar relatório | WorkspaceGuard   valida acesso; RNF-003 | Testes   de geração com usuário de outro workspace | 9 | 2 | 3 | 54 | MÉDIO | Validar   pertencimento ao workspace antes de iniciar geração; filtrar registros por   workspace_id no servidor | Dev   Back-end | Sprint   3 | 18 | HU-09   \| RN-013 \| RNF-002
12 | Geração   de Relatório PDF (HU-09) | Geração   de PDF bloqueia a interface do usuário (UI travada) | Experiência   degradada; impossibilidade de uso durante geração; abandono da funcionalidade | Processamento   síncrono do Typst sem feedback ao usuário | Cenário   3 HU-09 exige processamento assíncrono com indicador de carregamento | Testes   de UX durante geração de relatório extenso | 5 | 5 | 4 | 100 | ALTO | Implementar   geração assíncrona com indicador de progresso; timeout de 10s conforme   especificação HU-09 | Dev   Full-stack | Sprint   3 | 40 | HU-09   \| RNF-001
13 | Exclusão   de Dados (LGPD) (HU-05) | Dados   do usuário não removidos completamente após solicitação LGPD | Violação   da LGPD (Lei 13.709/2018); exposição a penalidades legais; perda de confiança | Exclusão   parcial: entidades relacionadas (logs, vínculos) não cascateadas | RN-011:   exclusão completa e irreversível; Cenário 1 HU-05 | Verificação   direta no banco após exclusão; revisão de código de cascata | 10 | 3 | 3 | 90 | MÉDIO | Implementar   cascata de exclusão em todas as tabelas relacionadas ao usuário; confirmar   exclusão de todas as entidades no fluxo de HU-05 | Dev   Back-end / DPO | Sprint   4 | 30 | HU-05   \| RN-011 \| RN-012
14 | Exclusão   de Dados (LGPD) (HU-05) | Administrador   exclui conta sem transferir administração do workspace | Workspace   órfão; outros membros perdem acesso aos dados de saúde; dados permanentes   removidos | Ausência   de verificação de papel de admin antes de prosseguir com exclusão | Cenário   3 HU-05: sistema deve bloquear e solicitar transferência | Teste   de fluxo de exclusão como admin com membros ativos | 8 | 4 | 3 | 96 | MÉDIO | Verificar   role ADMIN e membros ativos antes de iniciar exclusão; exibir aviso e   bloquear fluxo até transferência | Dev   Back-end | Sprint   4 | 24 | HU-05   \| RN-001 \| RN-012
15 | Persistência   de Dados (RNF-005) | Dados   perdidos após reinicialização dos containers Docker | Perda   de histórico de saúde; indisponibilidade do sistema; impacto crítico para   usuários | Volume   Docker não configurado; MariaDB sem mapeamento persistente | RNF-005:   volume Docker mapeado para o host; Docker Compose | Testes   de reinicialização em ambiente Docker (critério RNF-005) | 9 | 2 | 4 | 72 | MÉDIO | Configurar   volume Docker persistente no docker-compose.yml; documentar e validar   mapeamento em testes de infraestrutura | Dev   DevOps | Sprint   1 | 18 | RNF-005   \| RNF-009
16 | Desempenho   das Operações Principais (RNF-001) | Tempo   de resposta superior a 150 ms nas operações principais | Experiência   degradada; abandono da plataforma; impacto em cuidados urgentes | Consultas   SQL não otimizadas; ausência de índices; processamento síncrono excessivo | Meta   de 150 ms para 90% das requisições (RNF-001) | Testes   via Network do navegador e Swagger; monitoramento de uptime | 6 | 4 | 4 | 96 | MÉDIO | Adicionar   índices nas colunas mais consultadas; implementar paginação no histórico;   otimizar queries do Entity Framework | Dev   Back-end | Sprint   3 | 48 | RNF-001   \| RNF-012
17 | Compatibilidade   de Navegadores (RNF-010) | Funcionalidades   com comportamento incorreto em Firefox ou Edge | Exclusão   de usuários que não utilizam Chrome; suporte incompleto | Uso   de APIs web não suportadas em todos os navegadores; falta de testes   cross-browser | RNF-010:   compatibilidade com Chrome, Edge e Firefox | Testes   manuais nos três navegadores | 5 | 4 | 5 | 100 | ALTO | Executar   testes manuais e automatizados nos três navegadores antes de cada release;   usar polyfills quando necessário | Dev   Front-end / QA | Sprint   4 | 50 | RNF-010
18 | Redefinição   de Senha (HU-10) | Link   de redefinição de senha utilizado mais de uma vez ou após expiração | Possibilidade   de redefinição não autorizada; comprometimento de conta | Link   não invalidado após uso ou sem controle de TTL | Cenário   3 HU-10: link válido por 1h e de uso único | Testes   de reuso de link expirado | 8 | 3 | 3 | 72 | MÉDIO | Armazenar   token de redefinição com TTL de 1h; invalidar imediatamente após uso;   invalidar todas as sessões ativas | Dev   Back-end | Sprint   3 | 24 | HU-10   \| RN-009



</body>

</html>
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/letic/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/letic/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:white;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#2E75B6;
	mso-pattern:black none;
	white-space:normal;}
.xl64
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#EBF3FB;
	mso-pattern:black none;
	white-space:normal;}
.xl65
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid black;
	background:#EBF3FB;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{color:black;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#EBF3FB;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{color:#375623;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#C6EFCE;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{color:black;
	font-size:9.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid black;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{color:black;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:#9C5700;
	font-size:9.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid black;
	background:#FFEB9C;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{color:white;
	font-size:13.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:1.0pt solid black;
	background:#1F3864;
	mso-pattern:black none;}
-->
</style>
</head>

<body link=blue vlink=purple>


FMEA – Análise dos Modos de Falha e seus Efeitos  \|    Elo de Cuidado – Grupo 10 / UCB 2026
--
Nº | Função /   Processo | Modo de Falha   Potencial | Efeito(s)   Potencial(is) da Falha | Causa(s)   Potencial(is) | Controles   Atuais de Prevenção | Controles   Atuais de Detecção | S     Severidade     (1-10) | O     Ocorrência     (1-10) | D     Detecção     (1-10) | RPN     (S×O×D) | Classificação     do Risco | Ação   Recomendada | Responsável | Prazo | RPN     Após Ação | HU / RN   Referência
1 | Autenticação   de Usuário (HU-02) | Usuário   acessa sistema sem credenciais válidas / token expirado não rejeitado | Acesso   indevido a dados sensíveis de saúde; violação de privacidade (LGPD) | Validação   ausente ou falha na verificação do JWT; sessão não encerrada após expiração | Autenticação   JWT obrigatória (RNF-003); bcrypt nas senhas | Testes   manuais de acesso sem login; revisão de endpoints (RNF-002) | 9 | 3 | 3 | 81 | MÉDIO | Implementar   middleware de validação JWT em todas as rotas protegidas; configurar TTL do   token; testes automatizados de segurança | Dev   Back-end | Sprint   1 | 27 | HU-02   \| RN-013 \| RNF-002 \| RNF-003
2 | Autenticação   de Usuário (HU-02) | Ausência   de bloqueio após múltiplas tentativas de login incorretas | Ataque   de força bruta; comprometimento de contas de cuidadores | Lógica   de bloqueio não implementada no back-end | Documentado   no Cenário 3 da HU-02 (bloqueio 15 min após 5 tentativas) | Testes   manuais de tentativas repetidas | 8 | 4 | 4 | 128 | ALTO | Implementar   contador de tentativas falhas com bloqueio temporário (15 min); logar evento   no AuditLog | Dev   Back-end | Sprint   1 | 32 | HU-02   \| RNF-003
3 | Criação   de Workspace (HU-01) | Workspace   criado sem sujeito acompanhado definido | Workspace   inconsistente; impossibilidade de registrar entradas vinculadas ao sujeito | Validação   de campos obrigatórios ausente no front-end ou back-end | Cenário   3 HU-01 prevê bloqueio com destaque de campo; RN-002 | Testes   de formulário com campos em branco | 7 | 3 | 3 | 63 | MÉDIO | Validação   client-side e server-side do campo 'sujeito'; flag is_subject obrigatória na   criação | Dev   Full-stack | Sprint   1 | 21 | HU-01   \| RN-001 \| RN-002
4 | Ingresso   por Convite (HU-03) | Código   de convite expirado ou inválido é aceito pelo sistema | Ingresso   não autorizado ao workspace; comprometimento de dados de saúde | Ausência   de verificação do campo expires_at antes de adicionar membro | RN-004:   expiração de 24h; RN-005: reutilização proibida | Testes   com códigos expirados e inexistentes (Cenários 2 e 3 HU-03) | 8 | 3 | 3 | 72 | MÉDIO | Verificar   expires_at no servidor antes de qualquer inclusão; invalidar código após uso;   retornar mensagens de erro específicas | Dev   Back-end | Sprint   2 | 24 | HU-03   \| RN-004 \| RN-005
5 | Registro   de Entrada no Diário (HU-04) | Entrada   salva com campos obrigatórios em branco (título/descrição) | Histórico   de saúde incompleto; dificuldade de interpretação clínica | Falta   de validação server-side; dependência exclusiva do front-end | Cenário   2 HU-04 prevê bloqueio e destaque de campos | Testes   de submissão com campos vazios | 7 | 4 | 3 | 84 | MÉDIO | Validação   obrigatória no back-end independente do front-end; retornar HTTP 400 com   detalhes | Dev   Back-end | Sprint   2 | 28 | HU-04   \| RN-013
6 | Registro   de Entrada no Diário (HU-04) | Registro   associado ao autor errado (author_id incorreto) | Perda   de rastreabilidade; auditoria comprometida; responsabilização incorreta | Extração   do author_id do payload em vez do token JWT autenticado | Token   JWT como única fonte de identidade do autor | Revisão   de código; testes de autoria | 9 | 2 | 4 | 72 | MÉDIO | Extrair   author_id exclusivamente do contexto de autenticação (claims do JWT); proibir   envio de author_id pelo cliente | Dev   Back-end | Sprint   2 | 18 | HU-04   \| RN-010
7 | Edição   de Registro (HU-06) | Membro   não-autor consegue editar registro de outro usuário | Adulteração   do histórico de saúde; violação de integridade dos dados | Verificação   de autoridade ausente ou bypassável no endpoint de edição | RN-008:   apenas autor pode editar; RoleGuard no front-end | Testes   manuais via Swagger sem token do autor (Cenário 2 HU-06) | 9 | 3 | 3 | 81 | MÉDIO | Verificação   server-side do author_id vs. usuário autenticado; retornar HTTP 403;   registrar tentativa no AuditLog | Dev   Back-end | Sprint   2 | 27 | HU-06   \| RN-008 \| RN-010
8 | Exclusão   de Registro (HU-07) | Registro   excluído fisicamente em vez de receber status 'deleted' | Perda   irreversível de dados de auditoria; não conformidade com RN-006 | Implementação   de DELETE físico no repositório em vez de UPDATE de status | RN-006:   exclusão lógica obrigatória; documentação de arquitetura | Verificação   direta no banco após exclusão | 8 | 3 | 4 | 96 | MÉDIO | Implementar   soft-delete via UPDATE status='deleted' + deleted_at; proibir DELETE físico   na camada de repositório | Dev   Back-end | Sprint   2 | 24 | HU-07   \| RN-006 \| RN-007 \| RN-010
9 | Exclusão   de Registro (HU-07) | Membro   comum exclui registro de outro usuário sem ser administrador | Comprometimento   do histórico colaborativo; perda de informações de saúde | Ausência   de verificação de papel (role) no endpoint de exclusão | RN-007:   apenas autor ou admin podem excluir; RoleGuard | Testes   com membro comum tentando excluir registro alheio | 8 | 3 | 3 | 72 | MÉDIO | Verificação   dupla server-side: author_id = usuário autenticado OR role = ADMIN; retornar   HTTP 403 | Dev   Back-end | Sprint   3 | 24 | HU-07   \| RN-007
10 | Registro   de Auditoria (RN-010) | Ação   sensível (edição/exclusão) não registrada no AuditLog | Perda   de rastreabilidade; não conformidade legal; impossibilidade de investigação   de incidentes | Chamada   ao AuditLog omitida na camada de serviço; falha de transação | RN-010:   100% das ações sensíveis devem ser registradas; RNF-006 | Verificação   direta na tabela AuditLog após ações (critério RNF-006: 100%) | 8 | 4 | 4 | 128 | ALTO | Implementar   registro de auditoria como parte da mesma transação da ação; usar padrão de   interceptor/decorator na camada de serviço | Dev   Back-end | Sprint   2 | 32 | RN-010   \| RNF-006 \| HU-06 \| HU-07
11 | Geração   de Relatório PDF (HU-09) | PDF   gerado com dados incorretos ou de workspace incorreto | Compartilhamento   de informações erradas com profissional de saúde; risco clínico | Ausência   de validação de vínculo do usuário ao workspace antes de gerar relatório | WorkspaceGuard   valida acesso; RNF-003 | Testes   de geração com usuário de outro workspace | 9 | 2 | 3 | 54 | MÉDIO | Validar   pertencimento ao workspace antes de iniciar geração; filtrar registros por   workspace_id no servidor | Dev   Back-end | Sprint   3 | 18 | HU-09   \| RN-013 \| RNF-002
12 | Geração   de Relatório PDF (HU-09) | Geração   de PDF bloqueia a interface do usuário (UI travada) | Experiência   degradada; impossibilidade de uso durante geração; abandono da funcionalidade | Processamento   síncrono do Typst sem feedback ao usuário | Cenário   3 HU-09 exige processamento assíncrono com indicador de carregamento | Testes   de UX durante geração de relatório extenso | 5 | 5 | 4 | 100 | ALTO | Implementar   geração assíncrona com indicador de progresso; timeout de 10s conforme   especificação HU-09 | Dev   Full-stack | Sprint   3 | 40 | HU-09   \| RNF-001
13 | Exclusão   de Dados (LGPD) (HU-05) | Dados   do usuário não removidos completamente após solicitação LGPD | Violação   da LGPD (Lei 13.709/2018); exposição a penalidades legais; perda de confiança | Exclusão   parcial: entidades relacionadas (logs, vínculos) não cascateadas | RN-011:   exclusão completa e irreversível; Cenário 1 HU-05 | Verificação   direta no banco após exclusão; revisão de código de cascata | 10 | 3 | 3 | 90 | MÉDIO | Implementar   cascata de exclusão em todas as tabelas relacionadas ao usuário; confirmar   exclusão de todas as entidades no fluxo de HU-05 | Dev   Back-end / DPO | Sprint   4 | 30 | HU-05   \| RN-011 \| RN-012
14 | Exclusão   de Dados (LGPD) (HU-05) | Administrador   exclui conta sem transferir administração do workspace | Workspace   órfão; outros membros perdem acesso aos dados de saúde; dados permanentes   removidos | Ausência   de verificação de papel de admin antes de prosseguir com exclusão | Cenário   3 HU-05: sistema deve bloquear e solicitar transferência | Teste   de fluxo de exclusão como admin com membros ativos | 8 | 4 | 3 | 96 | MÉDIO | Verificar   role ADMIN e membros ativos antes de iniciar exclusão; exibir aviso e   bloquear fluxo até transferência | Dev   Back-end | Sprint   4 | 24 | HU-05   \| RN-001 \| RN-012
15 | Persistência   de Dados (RNF-005) | Dados   perdidos após reinicialização dos containers Docker | Perda   de histórico de saúde; indisponibilidade do sistema; impacto crítico para   usuários | Volume   Docker não configurado; MariaDB sem mapeamento persistente | RNF-005:   volume Docker mapeado para o host; Docker Compose | Testes   de reinicialização em ambiente Docker (critério RNF-005) | 9 | 2 | 4 | 72 | MÉDIO | Configurar   volume Docker persistente no docker-compose.yml; documentar e validar   mapeamento em testes de infraestrutura | Dev   DevOps | Sprint   1 | 18 | RNF-005   \| RNF-009
16 | Desempenho   das Operações Principais (RNF-001) | Tempo   de resposta superior a 150 ms nas operações principais | Experiência   degradada; abandono da plataforma; impacto em cuidados urgentes | Consultas   SQL não otimizadas; ausência de índices; processamento síncrono excessivo | Meta   de 150 ms para 90% das requisições (RNF-001) | Testes   via Network do navegador e Swagger; monitoramento de uptime | 6 | 4 | 4 | 96 | MÉDIO | Adicionar   índices nas colunas mais consultadas; implementar paginação no histórico;   otimizar queries do Entity Framework | Dev   Back-end | Sprint   3 | 48 | RNF-001   \| RNF-012
17 | Compatibilidade   de Navegadores (RNF-010) | Funcionalidades   com comportamento incorreto em Firefox ou Edge | Exclusão   de usuários que não utilizam Chrome; suporte incompleto | Uso   de APIs web não suportadas em todos os navegadores; falta de testes   cross-browser | RNF-010:   compatibilidade com Chrome, Edge e Firefox | Testes   manuais nos três navegadores | 5 | 4 | 5 | 100 | ALTO | Executar   testes manuais e automatizados nos três navegadores antes de cada release;   usar polyfills quando necessário | Dev   Front-end / QA | Sprint   4 | 50 | RNF-010
18 | Redefinição   de Senha (HU-10) | Link   de redefinição de senha utilizado mais de uma vez ou após expiração | Possibilidade   de redefinição não autorizada; comprometimento de conta | Link   não invalidado após uso ou sem controle de TTL | Cenário   3 HU-10: link válido por 1h e de uso único | Testes   de reuso de link expirado | 8 | 3 | 3 | 72 | MÉDIO | Armazenar   token de redefinição com TTL de 1h; invalidar imediatamente após uso;   invalidar todas as sessões ativas | Dev   Back-end | Sprint   3 | 24 | HU-10   \| RN-009



</body>

</html>
