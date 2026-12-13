# 🔐 Controle de Acesso

Atividade prática realizada no Cisco Packet Tracer, durante o curso **Segurança de Endpoint**, na participação do programa **Mulher Digital**, com o objetivo de configurar mecanismos de autenticação e autorização para controlar o acesso de usuários a redes sem fio e serviços de rede, como e-mail e FTP.

## 📷 Topologia

Visão geral do ambiente de rede, com os dispositivos e servidores utilizados na atividade.

<img src="imagens/img-sede.png" alt="Topologia da sede">

## 🎯 Objetivos

- Configurar credenciais de autenticação AAA para acesso à rede sem fio.
- Configurar contas de usuários e serviços de e-mail.
- Verificar o envio e o recebimento de mensagens.
- Configurar contas de usuários e privilégios de acesso ao servidor FTP.
- Realizar transferências de arquivos utilizando comandos FTP.
- Compreender a diferença entre autenticação e autorização.

## 🔎 Cenário

A atividade apresenta um ambiente corporativo com diferentes usuários e serviços de rede que exigem mecanismos de controle de acesso.

O objetivo foi configurar a autenticação dos usuários por meio de um servidor AAA, habilitar serviços de e-mail e FTP e estabelecer diferentes níveis de permissão para os usuários, permitindo controlar quais operações podem realizar nos recursos disponíveis.

## 🛠️ Configurações realizadas

### Parte 1 – Configuração da autenticação AAA

Inicialmente, foi habilitado o serviço AAA no servidor **AAA-RADIUS**, responsável por autenticar os usuários que desejam acessar a rede sem fio.

Foram criadas duas contas de acesso:

- `user1`
- `user2`

Em seguida, os dispositivos **HQ-Laptop-1** e **HQ-Laptop-2** foram configurados para utilizar a rede sem fio `HQ-INT`, com autenticação WPA2 e as respectivas credenciais cadastradas no servidor AAA.

A configuração de IP foi definida como DHCP, permitindo que os dispositivos recebessem automaticamente seus endereços na rede `192.168.50.0/24`.

<img src="imagens/img-configuracao-autenticacao-HQ-laptop-1.png" alt="Configuração da autenticação sem fio no HQ-Laptop-1">

### Parte 2 – Configuração e utilização dos serviços de e-mail

**Configuração do servidor de e-mail:**

No servidor de e-mail, foram habilitados os protocolos:

- **SMTP:** responsável pelo envio de mensagens.
- **POP3:** utilizado para receber e acessar mensagens armazenadas no servidor.

Também foi configurado o domínio `mail.cyberhq.com` e criadas quatro contas de usuários:

- `HQuser1`
- `HQuser2`
- `BRuser1`
- `BRuser2`

**Configuração dos clientes de e-mail:**

Após a criação das contas, os clientes de e-mail dos dispositivos PC 1-1, PC 2-3, HQ-Laptop-1 e Net-Admin foram configurados com seus respectivos endereços de e-mail, nomes de usuário e senhas.

Foram informados os servidores de entrada e saída conforme as orientações da atividade, permitindo a comunicação entre os usuários da rede.

**Teste de envio e recebimento:**

Para verificar o funcionamento do serviço, foi enviado um e-mail do usuário Suk-Yi (PC 1-1) para Ajulo (PC 2-3).

No dispositivo de destino, foi realizada a atualização da caixa de entrada para receber e visualizar a mensagem enviada.

<img src="imagens/img-configuracao-contas-email.png" alt="Configuração das contas de e-mail">

<img src="imagens/img-configuracao-clientes-email.png" alt="Configuração dos clientes de e-mail">

### Parte 3 – Configuração e utilização dos serviços FTP

**Configuração do servidor FTP:**

Inicialmente, foi habilitado o serviço FTP no servidor correspondente, permitindo a transferência de arquivos entre os dispositivos da rede.

Em seguida, foram criadas três contas de usuários com diferentes privilégios de acesso:

| Usuário | Privilégios |
|---|---|
| `sukyi` | RWDNL – Ler, escrever, excluir, renomear e listar |
| `ajulo` | RWDNL – Ler, escrever, excluir, renomear e listar |
| `malia` | RWNL – Ler, escrever, renomear e listar |

A configuração de privilégios permite estabelecer quais operações cada usuário pode executar no servidor, restringindo determinadas ações conforme o nível de autorização concedido.

<img src="imagens/img-criacao-conta-usuario-ftp.png" alt="Criação das contas de usuários FTP">
**Acesso ao servidor e transferência de arquivos:**

Por meio do PC Net-Admin, foi estabelecida uma conexão com o servidor FTP utilizando o comando:

`ftp 192.168.75.2`

Após a autenticação com as credenciais do usuário `sukyi`, foram utilizados comandos para consultar e transferir arquivos:

- `dir` – lista os arquivos disponíveis no servidor.
- `get` – realiza o download de um arquivo do servidor.
- `put` – envia um arquivo do dispositivo para o servidor.
- `rename` – altera o nome de um arquivo.
- `delete` – exclui um arquivo do servidor.

Durante a prática, foi realizado o download do arquivo `aMessage.txt`, seguido da criação de um novo arquivo de texto, denominado `aMessage_new.txt`, que posteriormente foi enviado ao servidor FTP.

<img src="imagens/img-acessando-servidor-ftp.png" alt="Acesso ao servidor FTP">

**Verificação dos privilégios de acesso:**

Por fim, foi realizado um teste de autorização utilizando a conta `malia`, que possui permissões de leitura, escrita, renomeação e listagem, mas não possui permissão de exclusão.

Foram testadas duas operações:

- **Exclusão:** tentativa de remover o arquivo `aMessage_new.txt`.
- **Renomeação:** tentativa de alterar seu nome para `aMessage_rename.txt`.

Essa etapa permitiu verificar na prática como os privilégios configurados para cada usuário determinam as operações permitidas no servidor FTP.

<img src="imagens/img-verificando-privilegios-delete-rename.png" alt="Verificação dos privilégios de exclusão e renomeação">

## 🧪 Resultados da atividade

A atividade permitiu configurar e testar diferentes mecanismos de autenticação e autorização em um ambiente de rede corporativo.

Entre os resultados obtidos, destacam-se:

- Criação de contas de usuários no servidor AAA-RADIUS.
- Configuração da autenticação WPA2 na rede sem fio.
- Distribuição automática de endereços IP por DHCP.
- Habilitação dos serviços SMTP e POP3.
- Configuração de contas de e-mail para diferentes usuários.
- Envio e recebimento de mensagens entre dispositivos.
- Criação de contas FTP com diferentes níveis de privilégios.
- Transferência de arquivos entre um computador e o servidor FTP.
- Verificação das permissões de exclusão e renomeação de arquivos.

## 🧠 Conceitos praticados

- Gerenciamento de identidade e acesso (IAM)
- Autenticação
- Autorização
- AAA (Authentication, Authorization and Accounting)
- Servidor RADIUS
- WPA2
- DHCP
- SMTP
- POP3
- Serviços de e-mail
- FTP (File Transfer Protocol)
- Gerenciamento de usuários
- Controle de privilégios
- Transferência de arquivos
- Controle de acesso baseado em permissões

## 📌 O que aprendi

Esta atividade permitiu compreender a importância da autenticação e da autorização para proteger recursos e serviços em uma rede.

Durante a prática, pude trabalhar com o serviço AAA e entender como um servidor RADIUS pode centralizar a autenticação de usuários, permitindo controlar o acesso à rede sem fio por meio de credenciais individuais.

Também pude configurar serviços de e-mail e FTP, compreendendo como os protocolos SMTP e POP3 participam da comunicação por e-mail e como o FTP permite transferir arquivos entre dispositivos.

Um dos principais aprendizados foi observar como a autorização permite estabelecer diferentes níveis de acesso para cada usuário. Por meio da configuração de privilégios no servidor FTP, foi possível compreender que um usuário pode ter permissão para realizar determinadas operações, mas não necessariamente todas.

## 📁 Arquivo da atividade

- `atv-configure-o-controle-de-acesso.pka` — arquivo da atividade realizada no Cisco Packet Tracer.
