# 🔐 Configurar o SSH em um Switch

Atividade prática realizada no Cisco Packet Tracer, durante o curso **Dispositivos de Rede e Configuração Inicial**, na participação do programa **Mulher Digital**, com o objetivo de proteger o acesso administrativo a um switch e implementar uma conexão remota segura utilizando SSH.

## 📷 Topologia

[Topologia geral](LINK_DA_IMAGEM) ([image](LINK_DA_IMAGEM_RAW))

## 🎯 Objetivos

- Proteger as senhas armazenadas na configuração do switch.
- Configurar o acesso remoto seguro utilizando SSH.
- Gerar chaves RSA para criptografar as comunicações.
- Configurar autenticação por usuário e senha local.
- Restringir o acesso remoto, desabilitando o Telnet.
- Verificar o funcionamento da conexão SSH.

## 🔎 Cenário

O laboratório apresenta uma rede em que o **PC1** realiza o gerenciamento remoto do switch **S1**.

Inicialmente, o acesso ao switch era realizado por meio do protocolo Telnet, que transmite os dados em texto simples, sem criptografia.

O objetivo foi substituir esse método pelo SSH (*Secure Shell*), que oferece uma conexão remota criptografada, além de implementar medidas adicionais para proteger as senhas e restringir o acesso administrativo.

## 🛠️ Prática realizada

Durante a atividade, foram realizadas três etapas:

### Parte 1 – Proteção de senhas

- Acesso inicial ao switch S1 por meio do Telnet.
- Verificação da configuração para identificar senhas armazenadas em texto simples.
- Aplicação do comando `service password-encryption` para criptografar as senhas em texto simples na configuração.

### Parte 2 – Configuração do SSH

- Configuração do nome de domínio `netacad.pka`.
- Geração de chaves RSA com comprimento de 1024 bits.
- Criação do usuário local `administrator` com senha definida.
- Configuração das linhas VTY para utilizar a autenticação do banco de usuários local.
- Restrição das conexões remotas ao protocolo SSH por meio do comando `transport input ssh`.
- Remoção da senha anteriormente configurada nas linhas VTY.

### Parte 3 – Verificação do SSH

- Encerramento da sessão Telnet.
- Teste de uma nova conexão Telnet para verificar se o acesso havia sido bloqueado.
- Tentativa de conexão remota utilizando SSH.
- Autenticação com o usuário local configurado.
- Acesso ao modo EXEC privilegiado e salvamento da configuração final.

## 🧪 Verificação

Após as configurações, foram realizados testes para confirmar a implementação das medidas de segurança.

O acesso via Telnet foi bloqueado, conforme esperado, enquanto a conexão SSH permitiu o acesso remoto ao switch utilizando as credenciais do usuário local.


## 🧠 Conceitos praticados

- Segurança de redes
- SSH (*Secure Shell*)
- Telnet
- Criptografia de senhas
- Chaves RSA
- Autenticação local
- Linhas VTY
- Acesso remoto seguro
- Configuração de switches Cisco
- Gerenciamento de dispositivos de rede

## 📌 O que aprendi

Esta atividade permitiu compreender a importância de proteger o acesso administrativo aos dispositivos de rede, principalmente ao realizar configurações remotamente.

Na prática, pude observar a diferença entre Telnet e SSH, entendendo por que o SSH é a alternativa mais segura para o gerenciamento remoto, pois utiliza criptografia para proteger os dados transmitidos.

Também pratiquei a configuração de chaves RSA, a criação de usuários locais e a restrição de acesso às linhas VTY, reforçando conceitos importantes de segurança de redes.

## 📁 Arquivo da atividade

- `atv configuração do SSH.pka` — arquivo da atividade realizada no Cisco Packet Tracer.6
