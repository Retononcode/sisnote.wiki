<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

</head>
<body>

  <h1>Documentação do SisNote v1</h1>

  <h2>Introdução</h2>
  <p>O <strong>SisNote v1</strong> é um sistema de gerenciamento de notas e compromissos que permite aos usuários armazenar e organizar suas anotações e compromissos de maneira eficiente. Possui funcionalidades como cadastro de usuários, login, criação e exclusão de notas, além de um calendário para compromissos.</p>

  <h2>Requisitos do Sistema</h2>
  <ul>
    <li>Servidor web (Apache ou Nginx)</li>
    <li>PHP 7.4 ou superior</li>
    <li>MySQL 5.7 ou superior</li>
    <li>Composer (se necessário para gerenciamento de dependências)</li>
  </ul>

  <h2>Estrutura do Projeto</h2>
  <pre>
/sisnote-v1/
│── admin/                   # Módulo administrativo
│── css/                     # Estilos do sistema
│── includes/                # Arquivos de inclusão reutilizáveis
│── uploads/                 # Diretório de uploads e backups do banco de dados
│── db.php                   # Configuração da conexão com o banco de dados
│── index.php                # Página inicial
│── login.php                # Página de login
│── cadastro.php             # Página de cadastro
│── notas.php                # Gerenciamento de notas
│── compromissos.php         # Gerenciamento de compromissos
│── painel.php               # Painel de controle
│── logout.php               # Logout do sistema
│── save_event.php           # Salva compromissos no banco
│── fetch_events.php         # Busca eventos para exibição no calendário
  </pre>

  <h2>Configuração do Banco de Dados</h2>

  <h3>1. Criando o Banco de Dados</h3>
  <pre>CREATE DATABASE sisnote;</pre>

  <h3>2. Importação da Estrutura</h3>
  <p>No diretório <code>uploads/</code>, há backups do banco de dados no formato .sql. Para importar:</p>
  <pre>mysql -u seu_usuario -p sisnote &lt; sisnote.sql</pre>

  <h3>3. Configuração do Arquivo <code>db.php</code></h3>
  <p>Edite o arquivo <code>db.php</code> e configure os dados de acesso ao MySQL:</p>
  <pre><code>&lt;?php
$host = 'localhost';
$usuario = 'root'; // Altere conforme necessário
$senha = ''; // Altere conforme necessário
$banco = 'sisnote';

$conn = new mysqli($host, $usuario, $senha, $banco);

if ($conn-&gt;connect_error) {
    die('Erro de conexão: ' . $conn-&gt;connect_error);
}
?&gt;</code></pre>

  <h2>Instalação e Configuração</h2>
  <ol>
    <li>Envie os arquivos do projeto para o servidor.</li>
    <li>Configure o banco de dados conforme as instruções acima.</li>
    <li>Acesse o sistema no navegador: <code>http://seu-servidor/sisnote-v1</code></li>
    <li>Crie um usuário para acessar o sistema.</li>
  </ol>

  <h2>Módulo Administrativo</h2>
  <p>O painel administrativo pode ser acessado via:</p>
  <pre>http://seu-servidor/sisnote-v1/admin/admin.php</pre>
  <p><strong>Nota:</strong> o login do administrador deve ser criado no banco de dados manualmente.</p>

  <h2>Funcionalidades Principais</h2>
  <ul>
    <li>Cadastro e login de usuários</li>
    <li>Gerenciamento de notas (criação, edição e exclusão)</li>
    <li>Calendário de compromissos</li>
    <li>Painel administrativo para gerenciamento de usuários</li>
  </ul>

  <h2>Segurança</h2>
  <ul>
    <li>Modifique as credenciais padrão do banco de dados para maior segurança.</li>
    <li>Restringir o acesso ao diretório <code>admin/</code> com autenticação adicional.</li>
  </ul>

  <h2>Conclusão</h2>
  <p>O <strong>SisNote v1</strong> é uma solução simples e eficiente para gerenciar notas e compromissos. Ele pode ser personalizado de acordo com suas necessidades alterando os arquivos PHP e CSS.</p>

  <p><strong>Contato:</strong> <a href="mailto:retononcode@gmail.com">retononcode@gmail.com</a></p>

</body>
</html>
