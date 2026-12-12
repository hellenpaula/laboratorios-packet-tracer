# 🛡️ Investigar um Cenário de Ameaças

Atividade prática realizada no Cisco Packet Tracer, durante o curso **Segurança de Endpoint**, na participação do programa **Mulher Digital**, com o objetivo de investigar vulnerabilidades de segurança em diferentes cenários de rede e compreender como elas podem ser exploradas por agentes de ameaças.

## 📷 Topologia

<img src="imagens/img-topologia-geral.png" alt="Topologia geral" >

## 🎯 Objetivos

- Investigar vulnerabilidades relacionadas à configuração de redes.
- Identificar riscos associados a redes de convidados.
- Compreender como ataques de phishing podem comprometer dispositivos e usuários.
- Investigar vulnerabilidades em redes sem fio e serviços DNS.
- Analisar possíveis formas de exploração e medidas de prevenção.

## 🔎 Cenário

A atividade apresenta três situações diferentes em que vulnerabilidades de segurança podem ser exploradas por agentes de ameaças.

O objetivo foi investigar como falhas na configuração de dispositivos, ataques de phishing e o uso de redes sem fio falsas podem comprometer a segurança de uma rede e de seus usuários.

## 🛠️ Investigação realizada

### Parte 1 – Vulnerabilidade de configuração de rede

Investigação de uma rede doméstica que possuía uma rede sem fio para convidados configurada incorretamente, permitindo que dispositivos externos acessassem equipamentos da rede local.

Durante a investigação, foram realizados:

- Testes de conectividade utilizando o comando `ping`.
- Identificação do gateway padrão com `ipconfig`.
- Acesso à interface de administração do roteador.
- Análise das configurações das redes sem fio.
- Verificação das configurações de segurança e da rede Guest.
- Identificação dos riscos relacionados à falta de isolamento entre convidados e dispositivos da rede doméstica.

**Vulnerabilidade identificada:** configuração inadequada da rede de convidados, permitindo acesso aos dispositivos da rede local.

**Medidas de segurança:** habilitar o isolamento da rede Guest, utilizar senhas fortes e manter o roteador atualizado.

### Parte 2 – Vulnerabilidade de malware de phishing

Simulação de um ataque de phishing por meio da elaboração de um e-mail com uma mensagem criada para induzir usuários a acessar um endereço mal-intencionado.

Durante a atividade, foram realizados:

- Elaboração de uma mensagem simulando um e-mail de phishing.
- Inclusão do endereço `pix.example.com` na mensagem.
- Preparação do envio para três usuários da rede.

**Observação:** durante essa etapa, ocorreu um problema no envio dos e-mails pelo ambiente do Packet Tracer. Dessa forma, não foi possível concluir o recebimento das mensagens pelos dispositivos de destino nem a simulação do acesso ao endereço pelos usuários. A mensagem elaborada foi registrada por meio de uma captura de tela.

**Vulnerabilidade explorada no cenário:** engenharia social, utilizando mensagens fraudulentas para induzir usuários a acessar endereços mal-intencionados.

### Parte 3 – Vulnerabilidade de rede sem fio e DNS

Investigação de um cenário em que um agente de ameaças utiliza um ponto de acesso sem fio não autorizado para atrair usuários e interceptar seu tráfego de rede.

Durante a investigação, foram realizados:

- Análise dos dispositivos presentes na mochila do agente de ameaças.
- Identificação das redes sem fio disponíveis no ambiente.
- Conexão do dispositivo à rede `Cafe_WI-FI_FAST`.
- Tentativa de acesso ao site `friends.example.com`.
- Comparação das configurações de endereço IP entre os dispositivos.
- Investigação das configurações de DHCP e DNS.
- Análise da relação entre o endereço do servidor DNS e o redirecionamento para o servidor mal-intencionado.

**Vulnerabilidade explorada:** utilização de um ponto de acesso não autorizado associado à manipulação do serviço DNS para redirecionar usuários a um servidor mal-intencionado.

## 🧪 Resultados da investigação

A atividade permitiu investigar diferentes vulnerabilidades e observar como configurações inadequadas e técnicas de engenharia social podem comprometer a segurança de uma rede.

### Parte 1 – Rede de convidados
<img src="imagens/img-seguranca-rede-convidados.png" alt="Configuração da rede de convidados" >

### Parte 2 – Simulação de phishing

<img src="imagens/img-mensagem-pishing.png" alt="Mensagem de phishing elaborada" >

**Observação:** a imagem registra a mensagem preparada para a simulação. O envio não foi concluído devido a uma falha no ambiente do Packet Tracer.

### Parte 3 – Rede sem fio e DNS

<img src="imagens/img-rede-wifi-falsa.png" alt="Conexão à rede Wi-Fi falsa" >

<img src="imagens/img-config-endereco-dispositivos-cafe" alt="Conexão à rede Wi-Fi falsa" >

## 🧠 Conceitos praticados

- Vulnerabilidades de rede
- Segurança de redes sem fio
- Rede Guest (rede de convidados)
- Nmap
- `ping`
- `ipconfig`
- Engenharia social
- Phishing
- Malware
- Ponto de acesso não autorizado (*Rogue Access Point*)
- Interceptação de tráfego
- DHCP
- DNS
- Sequestro de DNS (*DNS Hijacking*)
- Prevenção e mitigação de ameaças

## 📌 O que aprendi

Esta atividade permitiu compreender como diferentes vulnerabilidades podem ser exploradas para comprometer a segurança de uma rede e de seus usuários.

Durante as investigações, pude observar a importância de configurar corretamente as redes de convidados, reconhecer tentativas de phishing e identificar os riscos associados à conexão em redes sem fio não confiáveis.

Também pude aprofundar meus conhecimentos sobre os serviços DHCP e DNS, compreendendo como configurações desses serviços podem ser utilizadas em cenários de ataques e redirecionamento de usuários.

A atividade reforçou a importância da análise de vulnerabilidades, da configuração adequada dos dispositivos e da conscientização dos usuários como medidas fundamentais para a prevenção de ameaças digitais.

## 📁 Arquivo da atividade

- `atv-investigue-um-cenario-de-ameacas.pka` — arquivo da atividade realizada no Cisco Packet Tracer.
