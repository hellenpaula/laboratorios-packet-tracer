# 🔒 Configurar ACLs IPv4 Padrão Numeradas

Atividade prática realizada no Cisco Packet Tracer, durante o curso **Segurança de Endpoint**, na participação do programa **Mulher Digital**, com o objetivo de configurar listas de controle de acesso (ACLs) padrão numeradas para restringir o tráfego entre redes, conforme políticas de segurança estabelecidas.

## 📷 Topologia

<img src="imagens/img-topologia-rede.png" alt="Topologia da rede">

## 🎯 Objetivos

- Planejar regras de controle de acesso conforme políticas de rede.
- Configurar ACLs padrão numeradas nos roteadores R2 e R3.
- Aplicar as listas de acesso às interfaces de rede.
- Verificar o funcionamento das ACLs por meio de comandos e testes de conectividade.

## 🔎 Cenário

A atividade apresenta uma rede com três roteadores, estações de trabalho e servidores, utilizando EIGRP para o roteamento entre as redes.

O objetivo foi implementar duas políticas de segurança: bloquear o acesso da rede `192.168.11.0/24` ao servidor web e impedir a comunicação entre as redes `192.168.10.0/24` e `192.168.30.0/24`, mantendo os demais acessos permitidos.

## 🛠️ Configurações realizadas

### Parte 1 – Planejamento das ACLs

Inicialmente, foram realizados testes de conectividade utilizando `ping` para verificar a comunicação entre os dispositivos antes da aplicação das regras.

Em seguida, foram analisadas as políticas de segurança para definir as restrições necessárias:

- **R2:** bloquear o acesso da rede `192.168.11.0/24` ao servidor web `192.168.20.254`.
- **R3:** bloquear a comunicação da rede `192.168.10.0/24` com a rede `192.168.30.0/24`.

Nos dois roteadores, os demais tráfegos deveriam permanecer permitidos.

### Parte 2 – Configuração e aplicação das ACLs

Foram criadas ACLs padrão numeradas com o número `1` nos roteadores R2 e R3.

**Configuração no R2:**

```bash
access-list 1 deny 192.168.11.0 0.0.0.255
access-list 1 permit any
```

A lista foi aplicada na saída da interface GigabitEthernet 0/0:

```bash
interface GigabitEthernet0/0
ip access-group 1 out
```

<img src="imagens/img-config-aplicar-acl-numerada-no-r2.png" alt="Configuração da ACL no R2">

**Configuração no R3:**

```bash
access-list 1 deny 192.168.10.0 0.0.0.255
access-list 1 permit any
```

A ACL também foi aplicada na saída da interface GigabitEthernet 0/0:

```bash
interface GigabitEthernet0/0
ip access-group 1 out
```

<img src="imagens/img-config-aplicar-acl-numerada-no-r3.png" alt="Configuração da ACL no R3">

A instrução `deny` bloqueia o tráfego da rede de origem especificada, enquanto `permit any` permite as demais origens, evitando o bloqueio de todo o tráfego não correspondido.

### Parte 3 – Verificação das ACLs

Após a configuração, foram utilizados os comandos:

- `show access-lists` – verifica as regras e os contadores de pacotes.
- `show running-config` – consulta a configuração dos roteadores.
- `show ip interface gigabitethernet 0/0` – verifica a aplicação da ACL na interface.

Também foram realizados testes com `ping` para confirmar as restrições de comunicação entre as redes.

**Resultados esperados:**

| Origem | Destino | Resultado |
|---|---|---|
| PC1 – `192.168.10.10` | `192.168.11.10` | Permitido |
| PC1 – `192.168.10.10` | Servidor Web – `192.168.20.254` | Permitido |
| `192.168.11.10` | Servidor Web – `192.168.20.254` | Bloqueado |
| PC1 – `192.168.10.10` | `192.168.30.10` | Bloqueado |
| `192.168.11.10` | `192.168.30.10` | Permitido |
| `192.168.30.10` | Servidor Web – `192.168.20.254` | Permitido |

Por fim, o comando `show access-lists` foi executado novamente para verificar os contadores de correspondência das regras, permitindo observar os pacotes permitidos e bloqueados.

<img src="imagens/img-verificacao-canais-acl.png" alt="Verificação da aplicação das ACLs">

<img src="imagens/img-verificacao-config-funcionalidade-acl.png" alt="Verificação da configuração e funcionalidade das ACLs">

## 🧠 Conceitos praticados

- ACL (Access Control List)
- ACL padrão numerada
- Endereçamento IPv4
- Máscara curinga (*Wildcard Mask*)
- Instruções `permit` e `deny`
- Filtragem de tráfego
- Aplicação de ACL em interfaces
- Direção de saída (*outbound*)
- Roteamento EIGRP
- Testes de conectividade com `ping`

## 📌 O que aprendi

A atividade permitiu compreender como ACLs padrão numeradas podem controlar o tráfego entre diferentes redes, utilizando endereços IP de origem para definir permissões e bloqueios.

Durante a prática, pude configurar regras em diferentes roteadores, aplicar as listas de acesso às interfaces e verificar seus efeitos por meio de testes de conectividade.

Também pude reforçar o entendimento sobre máscaras curinga (*Wildcard Masks*) e sobre a importância da ordem das instruções e da aplicação correta das ACLs para evitar bloqueios indesejados na rede.

## 📁 Arquivo da atividade

- `atv-configurar-acls-ipv4-padrao-numeradas.pka` — arquivo da atividade realizada no Cisco Packet Tracer.
