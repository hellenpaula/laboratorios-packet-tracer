# 🛡️ Atividade – Configure um ZPF

Atividade tutorada realizada no **Cisco Packet Tracer**, durante o curso **Defesa de Rede**, na participação do programa **Mulher Digital**, com foco na configuração de um firewall baseado em zonas (Zone-Based Policy Firewall – ZPF) no roteador R3.

## 📷 Topologia

<img src="imagens/img-topologia-geral.png" alt="Topologia geral">

## 🎯 Objetivos

- Verificar a conectividade antes da configuração do firewall.
- Configurar zonas de segurança e políticas de inspeção no R3.
- Verificar o funcionamento do ZPF utilizando ping, SSH e HTTP.

## 🔎 Cenário

Configuração de um firewall no roteador de borda R3 para permitir que dispositivos da rede interna acessem recursos externos, enquanto bloqueia conexões iniciadas por dispositivos externos em direção à rede interna.

## 🛠️ Configurações realizadas

**1. Verificação inicial de conectividade**

Antes da configuração do firewall, foram realizados testes de comunicação entre PC-A e PC-C utilizando ICMP e HTTP, além de conexões SSH com a interface S0/0/1 do R2.

<img src="imagens/img-verificacao-icmp-http.png" alt="Verificação de conectividade">

<img src="imagens/img-sessoes-estabelecidas-computador1-computador2.png" alt="Sessões estabelecidas entre os computadores">

**2. Criação das zonas de segurança**

No R3, foram criadas duas zonas: `INTERNAL` e `EXTERNAL`, representando, respectivamente, a rede interna e a rede externa.

<img src="imagens/img-criacao-2-zonas-seguranca.png" alt="Criação das zonas de segurança">

**3. Criação da ACL e do Class Map**

Foi criada uma ACL para identificar o tráfego originado na rede interna e um Class Map para selecionar esse tráfego para inspeção.

<img src="imagens/img-criando-acl-e-class-map.png" alt="Criação da ACL e do Class Map" >

**4. Criação do Policy Map e do Zone Pair**

Foi criado um Policy Map para inspecionar o tráfego correspondente ao Class Map. Em seguida, foi definido um Zone Pair, estabelecendo a zona interna como origem e a externa como destino.

<img src="imagens/img-criacao-mapa-politicas-e-definindo-par-de-zonas-origem-e-destino.png" alt="Criação do Policy Map e definição do Zone Pair">

**5. Associação das interfaces às zonas**

As interfaces correspondentes à rede interna e externa foram associadas às respectivas zonas de segurança no R3.

<img src="imagens/img-atribuindo-interface-de-roteador-zona-interna-e-externa.png" alt="Atribuição das interfaces às zonas">

## 🧪 Verificação

Após a configuração, foi utilizado o comando `show policy-map type inspect zone-pair sessions` para verificar as sessões inspecionadas pelo firewall e analisar as conexões estabelecidas.

<img src="imagens/img-comando-mapeamento-politicas.png" alt="Verificação das sessões e políticas">

Também foram realizados testes de SSH, HTTP e ICMP para verificar o comportamento da comunicação entre os dispositivos.

## 🧠 Conceitos praticados

- Zone-Based Policy Firewall (ZPF).
- Zonas de segurança interna e externa.
- Access Control List (ACL).
- Class Map e Policy Map.
- Zone Pair.
- Inspeção de tráfego e controle de sessões.
- Associação de interfaces às zonas de segurança.
- Verificação de conexões com ICMP, SSH e HTTP.

## 📌 O que aprendi

Aprendi a configurar um firewall baseado em zonas, organizando a rede em zonas de segurança e definindo políticas para controlar o tráfego entre elas. Também compreendi como a inspeção de estado permite acompanhar as conexões iniciadas pela rede interna e controlar o acesso de dispositivos externos.

## 📁 Arquivo da atividade

`atv-configure-a-zpf.pksz`
