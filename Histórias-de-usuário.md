<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Histórias de Usuário</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #1f2328;
    background: #ffffff;
    padding: 32px 16px;
    max-width: 900px;
    margin: 0 auto;
  }

  h1 {
    font-size: 2em;
    font-weight: 600;
    border-bottom: 1px solid #d0d7de;
    padding-bottom: 10px;
    margin-bottom: 24px;
  }

  .story {
    border: 1px solid #d0d7de;
    border-radius: 6px;
    margin-bottom: 16px;
    overflow: hidden;
  }

  .story-header {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 12px 16px;
    background: #f6f8fa;
    border-bottom: 1px solid #d0d7de;
  }

  .story-id {
    font-weight: 700;
    font-size: 0.85em;
    color: #ffffff;
    background: #0969da;
    padding: 2px 8px;
    border-radius: 12px;
    white-space: nowrap;
  }

  .story-role {
    font-weight: 600;
    font-size: 0.95em;
    color: #1f2328;
  }

  .story-body {
    padding: 16px;
    display: grid;
    grid-template-columns: 90px 1fr;
    gap: 8px 12px;
    align-items: start;
  }

  .label {
    font-size: 0.78em;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: #57606a;
    padding-top: 2px;
  }

  .value {
    font-size: 0.95em;
    color: #1f2328;
  }

  .label-quero  { color: #0969da; }
  .label-para   { color: #1a7f37; }

  .section-title {
    font-size: 1.25em;
    font-weight: 600;
    color: #1f2328;
    margin: 32px 0 12px;
    padding-bottom: 6px;
    border-bottom: 1px solid #d0d7de;
  }
</style>
</head>
<body>

<h1>📋 Histórias de Usuário</h1>

<!-- ── Workspace ─────────────────────────────────────────── -->
<div class="section-title">🏠 Workspace e Membros</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU1</span>
    <span class="story-role">Familiar de um idoso</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">criar um workspace e definir meu pai como o sujeito acompanhado</span>
    <span class="label label-para">Para</span>
    <span class="value">ter um espaço centralizado onde toda a família possa registrar e consultar o histórico de saúde dele</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU2</span>
    <span class="story-role">Administrador do workspace</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">gerar um código de convite com prazo de expiração</span>
    <span class="label label-para">Para</span>
    <span class="value">permitir que outros familiares e o cuidador contratado ingressem no workspace sem que eu precise cadastrá-los manualmente</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU3</span>
    <span class="story-role">Administrador do workspace</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">redefinir a senha de um membro que perdeu o acesso</span>
    <span class="label label-para">Para</span>
    <span class="value">garantir que ele volte a acompanhar o diário sem depender de fluxo externo de recuperação</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU4</span>
    <span class="story-role">Familiar convidado</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">ingressar no workspace usando o código enviado pelo administrador</span>
    <span class="label label-para">Para</span>
    <span class="value">começar a registrar e acompanhar as observações de saúde do meu familiar sem precisar criar um workspace do zero</span>
  </div>
</div>

<!-- ── Diário ─────────────────────────────────────────────── -->
<div class="section-title">📝 Registros do Diário</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU5</span>
    <span class="story-role">Cuidador responsável pelo idoso</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">registrar no diário que o paciente tomou os medicamentos do dia e como estava seu humor</span>
    <span class="label label-para">Para</span>
    <span class="value">que os familiares e o médico tenham visibilidade do estado de saúde no dia a dia, mesmo quando não estão presentes</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU6</span>
    <span class="story-role">Membro do workspace</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">editar uma entrada que registrei com informação incorreta sobre a dosagem de um medicamento</span>
    <span class="label label-para">Para</span>
    <span class="value">garantir que o histórico reflita o que realmente aconteceu, sem que o dado errado permaneça visível</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU7</span>
    <span class="story-role">Administrador do workspace</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">excluir uma entrada registrada por engano por um membro</span>
    <span class="label label-para">Para</span>
    <span class="value">manter o diário confiável sem remover permanentemente o dado do sistema</span>
  </div>
</div>

<!-- ── Consulta e Relatórios ──────────────────────────────── -->
<div class="section-title">📊 Consulta e Relatórios</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU8</span>
    <span class="story-role">Familiar que mora em outra cidade</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">visualizar o histórico de registros do workspace</span>
    <span class="label label-para">Para</span>
    <span class="value">acompanhar a evolução do estado de saúde do meu familiar mesmo à distância, sem precisar ligar para perguntar</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU9</span>
    <span class="story-role">Familiar responsável por levar o idoso ao médico</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">gerar um relatório em PDF com os registros do último mês</span>
    <span class="label label-para">Para</span>
    <span class="value">apresentar ao médico um histórico detalhado das observações feitas pela família e pelo cuidador</span>
  </div>
</div>

<!-- ── Uso Pessoal ─────────────────────────────────────────── -->
<div class="section-title">🧘 Uso Pessoal</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU10</span>
    <span class="story-role">Idoso que acompanha a própria saúde</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">registrar minhas próprias observações no workspace</span>
    <span class="label label-para">Para</span>
    <span class="value">contribuir com meu histórico de cuidado e manter minha família informada sobre como me sinto</span>
  </div>
</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU11</span>
    <span class="story-role">Pessoa que quer acompanhar a própria saúde mental</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">criar uma conta e um workspace pessoal onde sou o sujeito</span>
    <span class="label label-para">Para</span>
    <span class="value">ter um diário estruturado e com histórico onde posso registrar meu estado emocional ao longo do tempo</span>
  </div>
</div>

<!-- ── Dados e Privacidade ────────────────────────────────── -->
<div class="section-title">🔒 Dados e Privacidade</div>

<div class="story">
  <div class="story-header">
    <span class="story-id">HdU12</span>
    <span class="story-role">Usuário do sistema</span>
  </div>
  <div class="story-body">
    <span class="label label-quero">Quero</span>
    <span class="value">solicitar a exclusão completa dos meus dados</span>
    <span class="label label-para">Para</span>
    <span class="value">ter a garantia de que nenhuma informação minha permanece armazenada após encerrar o uso da aplicação</span>
  </div>
</div>

</body>
</html>