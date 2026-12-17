# 🔐 Atividade 16 – Configurar Cenário de ACLs Estendidas 1

Atividade prática realizada no **Cisco Packet Tracer**, durante o curso **Defesa de Rede**, na participação do programa **Mulher Digital**, com foco na configuração, aplicação e verificação de ACLs estendidas numeradas e nomeadas.

## 📷 Topologia

<img src="imagens/img-topologia-geral.png" alt="Topologia geral">

## 🎯 Objetivos

- Configurar, aplicar e verificar uma ACL estendida numerada.
- Configurar, aplicar e verificar uma ACL estendida nomeada.

## 🔎 Cenário

Dois funcionários precisam acessar serviços de um servidor. O PC1 deve ter acesso somente ao FTP, enquanto o PC2 deve acessar somente a Web. Ambos podem realizar ping no servidor, mas não devem se comunicar entre si.

## 🛠️ Configurações realizadas

**1. ACL estendida numerada – PC1**

No roteador R1, foi criada a ACL 100 para permitir o tráfego FTP e ICMP da rede do PC1 até o servidor.

```bash
access-list 100 permit tcp 172.22.34.64 0.0.0.31 host 172.22.34.62 eq ftp
access-list 100 permit icmp 172.22.34.64 0.0.0.31 host 172.22.34.62

interface gigabitEthernet 0/0
ip access-group 100 in
```

<img src="imagens/img-config-aplicar-verificar-acl-numerada-estendida%201.png" alt="Configuração da ACL numerada">

<img src="imagens/img-config-aplicar-verificar-acl-numerada-estendida%202.png" alt="Verificação da ACL numerada" >

**2. ACL estendida nomeada – PC2**

Foi criada a ACL `HTTP_ONLY` para permitir o tráfego HTTP e ICMP da rede do PC2 até o servidor.

```bash
ip access-list extended HTTP_ONLY
permit tcp 172.22.34.96 0.0.0.15 host 172.22.34.62 eq www
permit icmp 172.22.34.96 0.0.0.15 host 172.22.34.62

interface gigabitEthernet 0/1
ip access-group HTTP_ONLY in
```

<img src="imagens/img-config-aplicar-verificar-acl-nomeada-estendida.png" alt="Configuração da ACL nomeada" >

**3. Aplicação e verificação**

As ACLs foram aplicadas nas interfaces de entrada G0/0 e G0/1 do R1. A verificação foi feita com o comando `show access-lists` e testes de conectividade e acesso aos serviços.

<img src="imagens/img-aplicando-acl-na-interface.png" alt="Aplicação das ACLs nas interfaces" >

## 🧪 Resultados esperados

- **PC1:** acesso FTP e ping ao servidor permitidos; acesso aos demais destinos não autorizado pelas regras.
- **PC2:** acesso HTTP e ping ao servidor permitidos; acesso aos demais destinos não autorizado pelas regras.
- **PC1 e PC2:** comunicação entre si bloqueada pelas ACLs.

## 🧠 Conceitos praticados

- ACLs estendidas numeradas e nomeadas.
- Filtragem por endereço IP de origem e destino.
- Protocolos TCP e ICMP.
- Portas de serviços: FTP (21) e HTTP (80).
- Máscaras curinga (*wildcard masks*).
- Aplicação de ACLs nas interfaces e direção de entrada (`in`).
- Negação implícita de tráfego não permitido.

## 📌 O que aprendi

Aprendi a configurar ACLs estendidas para controlar o acesso a serviços específicos, utilizando protocolos, endereços de origem e destino e portas. Também pratiquei a aplicação de regras em diferentes interfaces e a verificação do tráfego permitido.

## 📁 Arquivo da atividade

`atv-configurar-cenario-acls-estendidas.pka`
