# 🔒 Configurar uma ACL Padrão Nomeada

Atividade prática realizada no Cisco Packet Tracer, durante o curso **Segurança de Endpoint**, na participação do programa **Mulher Digital**, com o objetivo de configurar uma Lista de Controle de Acesso (ACL) para restringir o acesso a um servidor de arquivos, permitindo a comunicação apenas entre dispositivos autorizados.

## 📷 Topologia

<img src="imagens/img-topologia-geral.png" alt="">

## 🎯 Objetivos

- Configurar uma ACL padrão nomeada no roteador.
- Definir regras de permissão e bloqueio por endereço IP.
- Aplicar a ACL a uma interface de rede.
- Verificar seu funcionamento por meio de testes de conectividade.

## 🔎 Cenário

A atividade apresenta uma rede em que um servidor de arquivos armazena dados utilizados pelas aplicações web.

A proposta foi permitir o acesso ao servidor somente pelo computador PC1 (Web Manager) e pelo Servidor Web, bloqueando as demais estações de trabalho.

## 🛠️ Configuração realizada

### Parte 1 – Configuração e aplicação da ACL

Inicialmente, foram realizados testes de conectividade com o comando `ping`, verificando que todas as estações conseguiam acessar os servidores antes da aplicação da ACL.

No roteador R1, foi criada a ACL padrão nomeada `File_Server_Restrictions`, com as seguintes regras:

```bash
ip access-list standard File_Server_Restrictions
permit host 192.168.20.4
permit host 192.168.100.100
deny any
```

As regras permitem o acesso dos endereços IP do PC1 e do Servidor Web, negando qualquer outra origem.

Após a configuração, foi utilizado o comando `show access-lists` para verificar as instruções cadastradas.

Em seguida, a ACL foi aplicada na saída da interface FastEthernet 0/1:

```bash
interface fastethernet 0/1
ip access-group File_Server_Restrictions out
```
<img src="imagens/img-configure-acl-padrao-nomeada.png"  alt="Configuração da ACL padrão nomeada">

### Parte 2 – Verificação da ACL

Após a aplicação, foram utilizados os seguintes comandos para verificar a configuração:

- `show access-lists` – exibe as regras e os contadores de pacotes.
- `show running-config` – consulta a configuração atual do roteador.
- `show ip interface fastethernet 0/1` – verifica a aplicação da ACL na interface.

Também foram realizados novos testes com `ping` para confirmar o funcionamento das regras.

**Resultado esperado:**
- PC1 e Servidor Web conseguem acessar o Servidor de Arquivos.
- As demais estações não conseguem acessar o Servidor de Arquivos.
- Todas as estações continuam conseguindo acessar o Servidor Web.

## 🧠 Conceitos praticados

- ACL (Access Control List)
- ACL padrão nomeada
- Endereços IPv4
- Controle de acesso à rede
- Instruções `permit` e `deny`
- Filtragem de tráfego
- Aplicação de ACL em interfaces
- Comandos de verificação Cisco IOS

## 📌 O que aprendi

A atividade permitiu compreender como as ACLs controlam o tráfego de uma rede por meio de regras de permissão e bloqueio.

Durante a prática, pude configurar uma ACL padrão nomeada, identificar a importância da ordem das instruções e verificar como o roteador utiliza os endereços IP de origem para controlar o acesso aos recursos da rede.

Também compreendi a importância de aplicar corretamente as listas de acesso às interfaces, considerando sua direção de entrada ou saída.

## 📁 Arquivo da atividade

- `atv-configuracao-acls-ipv4-nomeadas-padrao.pka` — arquivo da atividade realizada no Cisco Packet Tracer.
