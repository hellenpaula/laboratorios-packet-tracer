# 🏠 Segurança Física com Dispositivos IoT

Atividade prática realizada no Cisco Packet Tracer, durante o curso **Segurança de Endpoint**, na participação do programa **Mulher Digital**, com o objetivo de configurar dispositivos de Internet das Coisas (IoT) para reforçar a segurança residencial, permitindo seu monitoramento e controle por meio de um servidor de registro remoto.

## 📷 Topologia

Topologia geral da rede doméstica com os dispositivos de segurança IoT.

<img src="imagens/img-topologia-geral.png" alt="Topologia geral">

## 🎯 Objetivos

- Conectar dispositivos IoT a uma rede sem fio.
- Configurar a filtragem de endereços MAC no roteador.
- Registrar dispositivos IoT em um servidor remoto.
- Explorar o monitoramento e o controle dos dispositivos de segurança.
- Compreender a aplicação da IoT na segurança residencial.

## 🔎 Cenário

A atividade apresenta uma residência equipada com dispositivos inteligentes que auxiliam na proteção do ambiente, como sirene, portas, sensor de movimento e webcam.

O objetivo foi configurar esses dispositivos para se conectarem à rede doméstica **HomeNet** e se comunicarem com um servidor de registro IoT remoto, permitindo acompanhar seus estados e controlar determinadas funcionalidades por meio de uma interface web.

## 🛠️ Configurações realizadas

### Parte 1 – Conexão dos dispositivos IoT à rede

Inicialmente, foi realizada a conexão física entre a sirene e a porta residencial utilizando o cabo personalizado de IoT. Essa configuração permite que a abertura da porta acione a sirene.

Em seguida, os quatro dispositivos foram associados à rede sem fio **HomeNet**, utilizando as seguintes configurações:

- **SSID:** `HomeNet`
- **Autenticação:** WPA2-PSK
- **Senha:** `ciscorocks`
- **Configuração IP:** DHCP
- **Rede:** `192.168.0.0/24`

Após a conexão, foram identificados e registrados os endereços MAC dos dispositivos para configurar a filtragem no roteador.

**Dispositivos configurados:**
- `Home_Siren`
- `Home Doors`
- `Home_Motion_Sensor`
- `Home_Webcam`

**Filtragem de endereços MAC:**

Por meio da interface web do roteador doméstico, foi habilitada a filtragem MAC da rede sem fio de 2,4 GHz, configurada no modo de permissão de acesso.

Os quatro endereços MAC identificados foram adicionados à lista de dispositivos autorizados, restringindo a conexão à rede aos equipamentos cadastrados.

<img src="imagens/img-conectando-sirene-a-porta.png" alt="Conexão da sirene à porta">

<img src="imagens/img-associando-iot-a-rede-wireless-homenet.png" alt="Dispositivos associados à rede HomeNet">

<img src="imagens/img-filtragem-mac-dispositivos-iot.png" alt="Configuração da filtragem MAC">

### Parte 2 – Registro dos dispositivos no servidor IoT

Após conectar os dispositivos à rede, foi realizado o cadastro de uma conta no **ISP IoT Registration Server**, acessível pelo endereço `10.3.0.125`.

Em seguida, cada dispositivo foi configurado para utilizar um servidor remoto de registro, com os seguintes parâmetros:

- **Tipo de servidor:** Servidor remoto
- **Endereço:** `10.3.0.125`
- **Usuário:** `HomeUser`

Com as informações de acesso configuradas, foi realizada a conexão de cada dispositivo ao servidor de registro.

Após o processo, os dispositivos passaram a constar na plataforma, permitindo seu gerenciamento por meio da interface web.

<img src="imagens/img-registrar-iot-servidor-registro.png" alt="Registro dos dispositivos no servidor IoT">

<img src="imagens/img-registros-dispositivos-iot-no-servidor.png" alt="Dispositivos registrados no servidor">


### Parte 3 – Monitoramento e controle dos dispositivos IoT

Com os dispositivos registrados, foi explorada a interface do servidor para acompanhar seus estados e testar suas funcionalidades.

Foram analisados os seguintes dispositivos:

- **Home Doors:** permite controlar o estado da porta remotamente, ativando ou desativando o dispositivo.
- **Home_Webcam:** permite controlar a webcam por meio da interface do servidor.
- **Home_Motion_Sensor:** envia informações sobre a detecção de movimento ao servidor, permitindo o monitoramento do ambiente.
- **Home_Siren:** atua como um dispositivo de alerta, sendo acionada pela abertura da porta residencial.

Também foram realizados testes diretamente no ambiente residencial do Packet Tracer, utilizando a tecla ALT para interagir com os dispositivos e observar as alterações apresentadas no servidor de registro.

## 🧪 Resultados da atividade

A atividade permitiu configurar uma rede doméstica com dispositivos IoT integrados a um servidor remoto de registro.

Durante a prática, foram explorados os seguintes resultados:

- Conexão dos quatro dispositivos à rede sem fio protegida por WPA2-PSK.
- Configuração da filtragem MAC para autorizar os dispositivos cadastrados.
- Registro dos equipamentos no servidor remoto de IoT.
- Monitoramento dos estados dos dispositivos pela interface web.
- Testes de interação com a porta, a webcam e o sensor de movimento.
- Verificação da integração entre os dispositivos físicos simulados e o servidor de registro.

## 🧠 Conceitos praticados

- Internet das Coisas (IoT)
- Segurança física residencial
- Redes sem fio (Wi-Fi)
- WPA2-PSK
- Endereço MAC
- Filtragem de endereços MAC
- DHCP
- Servidor de registro IoT
- Monitoramento remoto
- Automação residencial
- Sensores de movimento
- Dispositivos de segurança inteligentes


## 📌 O que aprendi

Esta atividade permitiu compreender como dispositivos IoT podem ser integrados a uma rede doméstica para ampliar a segurança física de uma residência.

Durante a prática, pude trabalhar com configurações de redes sem fio, autenticação WPA2-PSK e filtragem de endereços MAC, entendendo como esses recursos ajudam a controlar o acesso dos dispositivos à rede.

Também pude explorar o funcionamento de um servidor de registro IoT, observando como diferentes equipamentos podem ser cadastrados, monitorados e controlados remotamente por meio de uma única interface.

## 📁 Arquivo da atividade

- `atividade.pka` — arquivo da atividade realizada no Cisco Packet Tracer.
