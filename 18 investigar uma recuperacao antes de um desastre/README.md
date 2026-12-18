# 🔄 Atividade 18 – Investigar uma Recuperação antes de um Desastre

Atividade prática realizada no **Cisco Packet Tracer**, durante o curso **Gerenciamento de Ameaças Cibernéticas**, na participação do programa **Mulher Digital**, com foco no backup e na restauração de configurações de um switch após uma falha de equipamento.

## 📷 Topologia

<img src="imagens/img-topologia-geral.png" alt="Topologia geral">


## 🎯 Objetivos

- Revisar a configuração de um switch.
- Fazer backup dos arquivos em um servidor TFTP.
- Substituir um switch com falha.
- Restaurar as operações da rede utilizando os arquivos de backup.

## 🔎 Cenário

Nesta atividade, foi realizada a substituição do switch MDF-1 por um equipamento sobressalente. Para recuperar as operações da rede, foram salvos os arquivos de configuração e VLANs em um servidor TFTP e, posteriormente, restaurados no novo switch.

## 🛠️ Configurações realizadas

**1. Revisão da configuração original**

No switch MDF-1, foram utilizados os comandos `dir nvram`, `show vlan` e `show running-config` para verificar os arquivos de inicialização, as VLANs configuradas e as principais informações de rede.

<img src="imagens/img-conteudo-da-nvram.png" alt="Conteúdo da NVRAM">

<img src="imagens/img-documentacao-de-vlans-e-configuracoes.png" alt="Documentação das VLANs e configurações">

<img src="imagens/img-verificacao-vlan-e-portas.png" alt="Verificação de VLANs e portas">


**2. Backup dos arquivos no servidor TFTP**

O serviço TFTP foi habilitado no servidor FTP, permitindo salvar os arquivos `vlan.dat` e `startup-config` do MDF-1.

Comandos utilizados:

```bash
copy flash tftp
copy startup-config tftp
```

Os arquivos foram enviados com os nomes `MDF-1_vlan.dat` e `MDF-1_startup-config`.

<img src="imagens/img-habilitar-servico-tftp-no-servidor-ftp.png" alt="Habilitação do serviço TFTP">

<img src="imagens/img-carregar-vlan.dat-e-arquivos-inicializacao-para-tftp.png" alt="Envio dos arquivos para o TFTP">

<img src="imagens/img-verificar-arquivos-no-servidor-tftp.png" alt="Verificação dos arquivos no servidor TFTP">


**3. Substituição do switch**

Foi adicionado o equipamento `spare-switch_01` ao rack, com suas interfaces inicialmente desativadas. Em seguida, as conexões físicas do MDF-1 foram transferidas para as mesmas portas do novo switch, respeitando o mapeamento original.

<img src="imagens/img-adicionando-novo-switch1.png" alt="Adição do switch sobressalente">

<img src="imagens/img-adicionando-novo-switch2.png" alt="Instalação do novo switch">

<img src="imagens/img-movendo-conexoes-do-switch-mdf1-para-novo-switch.png" alt="Transferência das conexões">

**4. Configuração inicial e restauração**

No novo switch, foram configurados manualmente os parâmetros necessários para acessar a rede e o servidor TFTP:

- VLAN 99 (`Admin`) e endereço IP `192.168.99.253/24`.
- Gateway padrão `192.168.99.1`.
- Interface Fa0/1 como porta de acesso na VLAN 75.
- Interface G0/1 como trunk, com VLAN nativa 99.

<img src="imagens/configurar-reposicao-switch01.png" alt="Configuração inicial do switch sobressalente">
Após testar a conectividade com o servidor TFTP (`192.168.75.2`), os arquivos de backup foram recuperados:

```bash
copy tftp flash
copy tftp startup-config
```

O arquivo `MDF-1_vlan.dat` foi restaurado como `vlan.dat`, e o arquivo `MDF-1_startup-config` como `startup-config`.

<img src="imagens/img-dowload-arquivos-vlan.dat-e-startupconfig-do-tftp.png" alt="Download dos arquivos do TFTP">

**5. Reinicialização e verificação**

O comando `reload` foi utilizado para reiniciar o switch e carregar a configuração restaurada. Após a inicialização, foram executados os comandos `show vlan` e `show ip interface brief` para verificar as VLANs e o estado das interfaces.

<img src="imagens/img3-recarregar-e-verificar-configuracao-do-switch.png" alt="Reinicialização e restauração – Parte 3">

<img src="imagens/img-verificacao-vlan-e-portas.png" alt="Verificação das VLANs e portas">

## 🧪 Resultados

A restauração foi concluída com sucesso. Após a reinicialização, o novo switch recuperou o hostname `MDF-1` e apresentou as VLANs 75, 99 e 999, além das configurações de inicialização restauradas.

A verificação das interfaces também mostrou portas conectadas em estado ativo (`up/up`), indicando a recuperação da conectividade física da rede.

## 🧠 Conceitos praticados

- NVRAM, RAM e memória Flash.
- Arquivos `startup-config` e `vlan.dat`.
- Backup e restauração via TFTP.
- Configuração de VLANs e trunk.
- Substituição de equipamentos de rede.
- Recuperação de configurações após falha.
- Verificação de interfaces e conectividade.

## 📌 O que aprendi

Aprendi a realizar o backup de configurações e VLANs em um servidor TFTP e a utilizá-los para restaurar um switch substituto. A atividade demonstrou a importância de manter cópias de segurança atualizadas para reduzir o tempo de recuperação e evitar a reconfiguração manual de toda a rede.

## 📁 Arquivo da atividade

`atividade.pka`
