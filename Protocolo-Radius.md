# Protocolo Radius

Remote Authentication Dial In User Service (RADIUS) é um protocolo da camada de rede que especifica e provê, de maneira descentralizada, serviços de autorização, autenticação e contabilização. Estes protocolo é voltado ao processo de gerenciamento de clientes que buscam utilizar determinado serviço da rede, geralmente utilizado por ISPs (Internet Service Providers), provedores de internet móvel e algumas redes privadas (corporativas ou educacionais, por exemplo).

Nos tópicos seguintes estão descritas as características do protocolo Radius, além da contextualização histórica da utilização do mesmo.

## Introduzindo o protocolo Radius

Foi desenvolvido pela Livingston Enterprises, em 1991, com o objetivo de acessar servidores de autenticação e protocolos de contabilização. Anos depois, foi introduzido como padrão do Internet Engineering Task Force. Devido a sua "fama" com a comunidade, o protocolo RADIUS passou a ser utilizado por ISP's em diversas empresas no gerenciamento de acessos a internet e outros serviços, como por exemplo redes privadas e serviços de e-mail.

As funções básicas de um servidor RADIUS são:
* autenticação de usuários ou dispositivos antes da concessão de acesso a rede.
* autorização de outros usuários ou dispositivos a usar determinados serviços providos pela rede.
* para informar sobre o uso de outros serviços.


## Radius

O protocolo RADIUS é, basicamente, um serviço baseado no protocolo UDP de pergunta e resposta. Estas perguntas e respostas seguem um padrão de tabela, onde cada variável possui um valor. Cada variável possui um número para representar seu nome em um dicionário.

Cada valor das variáveis podem ser: string, integer, octeto, ipaddr (endereço ip) e tipo estendido (caso seja necessário, para representar parâmetros personalizados de cada fabricante de equipamentos). Para acesso, o RADIUS possui as portas 1645 e 1812 para autenticação, e as portas 1646 1813 para contabilidade.

A arquitetura do RADIUS possui funções distintas para cada equipamento participante:
* **Cliente**: é o host que deseja usufruir de um recurso da rede, como por exemplo, uma estação que deseja se associar a um Access Point.

* **NAS (Network Autentication Server)**: é o host que recebe uma solicitação do cliente (o Access Point por exemplo) e autentica esse pedido no servidor RADIUS.

* **Servidor RADIUS**: é o host que validará o pedido do NAS. A resposta do pedido de autenticação pode ser positiva (Access-Accept) acompanhada da tabela de parâmetros de resposta ou negativa (Access-Reject) sem nenhum parâmetro.

 ### Benefícios de sua utilização

Dentre os benefícios de sua utilização, estão:
* Solução aberta e escalável;
* Amplo suporte;
* Fácil configuração;
* Separação entre segurança e comunicação de processos;
* Adaptável à grande parte dos sistemas de segurança;
* Viável com qualquer dispositivo de comunicação que suporta o protocolo cliente RADIUS;

### Arquitetura

A arquitetura cliente-servidor implementada pelo RADIUS provê, de maneira a obter suporte de toda a comunidade, uma solução aberta e escalável. Sua utilização em diversos contextos é totalmente viável devido a sua facilidade de adaptação. Em organizações que já investiram em sistemas de segurança, sua utilização se torna simples e viável, já que clientes podem modificar o servidor RADIUS de forma a executá-lo juntamente com qualquer sistema de segurança.

A natureza distributiva de RADIUS efetivamente separa os processos de segurança (realizada no servidor de autenticação) dos processos de comunicação (implementado pelo pool de modem pelo NAS (Network Access Server)), permitindo um único armazenamento de informação centralizada para informação de autorização e autenticação. 


## FREERADIUS

Falar sobre o freeRadius...

## Protocolo AAA

Falar sobre o protocolo AAA
