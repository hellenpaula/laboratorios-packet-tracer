# 🔐 Configurar Segurança de Rede Wireless

Atividade prática realizada no Cisco Packet Tracer, durante o curso Segurança de Endpoint, na participação do programa Mulher Digital, com o objetivo de configurar a segurança no roteador de uma rede sem fio.

## 🎯 Objetivos

- Configurar as definições básicas de segurança de um roteador sem fio.
- Proteger a rede wireless com autenticação WPA2-Personal e criptografia AES.
- Configurar a rede de convidados (GuestNet).
- Conectar notebooks e dispositivos IoT às redes sem fio.
- Verificar a conectividade e impedir a comunicação entre a rede doméstica e a rede de convidados.

## 🖥️ Topologia

A atividade apresenta uma rede doméstica com um roteador wireless, computadores, notebooks e dispositivos IoT, como webcam, sirene e fechadura inteligente.

<img src="imagens/img-topologia-geral.png" alt="Topologia da rede">

## 📋 Cenário

O roteador sem fio doméstico estava parcialmente configurado e apresentava problemas de segurança. Na atividade revisei as configurações, substituí as credenciais padrão, protegi as redes wireless e restringi o acesso da rede de convidados aos dispositivos da rede doméstica.

## 🛠️ Prática realizada

### 1. Configurações básicas de segurança do roteador

O primeiro passo foi acessar a interface administrativa do roteador pelo endereço `192.168.0.1`, utilizando as credenciais padrão.

Foram realizadas as seguintes alterações:

- **Alteração da senha administrativa:** substituição da senha padrão por uma nova senha.
- **Desativação do gerenciamento remoto:** restrição do acesso administrativo ao roteador, reduzindo a exposição a acessos externos.

Após salvar as alterações, foi necessário aguardar a reinicialização do roteador e verificar novamente a conectividade do computador.

### 2. Configuração da segurança das redes wireless

Foram configuradas as três redes sem fio do roteador, utilizando o mesmo SSID: **HomeNet**.

As configurações aplicadas foram:

- **SSID:** HomeNet
- **Transmissão SSID:** Habilitada
- **Modo de segurança:** WPA2-Personal
- **Criptografia:** AES
- **Senha:** ciscorocks

A transmissão do SSID foi habilitada para permitir que os dispositivos encontrem a rede. Ocultar o nome da rede não representa, por si só, uma proteção eficaz contra ataques.

<img src="imagens/img-configuracao-ssid.png" alt="Configuração do SSID" >

<img src="imagens/img-configurar-seguranca-redes-wireless.png" alt="Segurança das redes wireless" >

### 3. Configuração da rede de convidados (GuestNet)

A rede de convidados foi habilitada nas três redes sem fio do roteador, utilizando as seguintes configurações:

- **SSID:** GuestNet
- **Transmissão SSID:** Habilitada
- **Modo de segurança:** WPA2-Personal
- **Criptografia:** AES
- **Senha:** guestpass

Essa configuração permite disponibilizar uma rede separada para visitantes, com autenticação e proteção por senha.

<img src="imagens/img-configurar-seguranca-rede-wireless-guestnet.png" alt="Configuração de segurança da GuestNet" >

### 4. Conexão dos clientes wireless e dispositivos IoT

Após configurar as redes, os dispositivos foram conectados aos respectivos pontos de acesso.

**Notebooks:**
- Laptop doméstico 1: conectado à rede HomeNet.
- Laptop doméstico 2: conectado à rede GuestNet.

**Dispositivos IoT:**
- Home_Webcam
- Home_Siren
- Home Door

Os dispositivos IoT foram configurados para utilizar a rede HomeNet, com autenticação WPA2-PSK e a senha correspondente à rede.

Também foi utilizada a configuração DHCP para obter automaticamente os endereços IP da rede doméstica.

<img src="imagens/img-conectividade-sem-fio-homenet.png" alt="Conectividade sem fio HomeNet">

<img src="imagens/img-conectividade-sem-fio-guestnet.png" alt="Conectividade sem fio GuestNet">

<img src="imagens/img-conectividade-sem-fio-iot.png" alt="Conectividade dos dispositivos IoT">

### 5. Verificação da conectividade e isolamento das redes

Na etapa final, foram realizados testes para verificar a conectividade dos notebooks.

Primeiro, foi verificado o acesso à internet por meio do navegador, utilizando o endereço `www.ptsecurity.com`.

Em seguida, foi realizado um teste de comunicação entre os dispositivos das redes HomeNet e GuestNet utilizando o comando `ping`.

Inicialmente, o Laptop doméstico 2, conectado à GuestNet, conseguia alcançar o Laptop doméstico 1, conectado à HomeNet.

Para corrigir essa situação, foi desabilitada no roteador a opção **Permitir que os convidados se encontrem e acessem a rede local**.

Após salvar a configuração, o teste de ping foi realizado novamente. A comunicação entre os dispositivos das duas redes deveria falhar, demonstrando o isolamento da rede de convidados.

## 📸 Resultados da atividade

As imagens abaixo registram as principais etapas de configuração e verificação realizadas durante a prática:

- Alteração da senha administrativa do roteador.
- Desativação do gerenciamento remoto.
- Configuração dos SSIDs e da segurança wireless.
- Configuração da rede de convidados.
- Conexão dos notebooks e dispositivos IoT.

<img src="imagens/atv-alteracao-senha-roteador.png" alt="Alteração da senha do roteador">

<img src="imagens/atv-gerenciamento-remoto-desativado.png" alt="Gerenciamento remoto desativado">

## 📚 Conceitos praticados

- **SSID:** nome utilizado para identificar uma rede sem fio.
- **WPA2-Personal:** protocolo de segurança que utiliza uma chave pré-compartilhada para autenticar dispositivos.
- **AES:** algoritmo de criptografia utilizado para proteger a comunicação wireless.
- **Rede de convidados (GuestNet):** rede destinada a visitantes, que pode ser isolada da rede local principal.
- **Gerenciamento remoto:** recurso que permite administrar o roteador a partir de uma conexão externa.
- **DHCP:** protocolo responsável por distribuir automaticamente endereços IP aos dispositivos.
- **Dispositivos IoT:** equipamentos conectados à rede, como câmeras, sensores e dispositivos inteligentes.
- **Isolamento de rede:** restrição da comunicação entre dispositivos ou redes diferentes.

## 💡 O que aprendi

Nesta atividade, pratiquei a configuração de segurança de um roteador wireless, desde a alteração das credenciais administrativas até a proteção das redes com WPA2-Personal e AES.

Também compreendi a importância de separar a rede de convidados da rede doméstica, evitando que visitantes tenham acesso aos dispositivos conectados à rede principal.

A prática reforçou como configurações simples, quando aplicadas corretamente, ajudam a reduzir vulnerabilidades e melhorar a segurança de uma rede sem fio.

## 📁 Arquivo da atividade

`atv-configurar-fortalecimento-e-seguranca-do-roteador-sem-fio.pka`
