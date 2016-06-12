## História

Na década de 80, foi observada a necessidade de desenvolver um protocolo que organizasse entradas num serviço de nomes de forma hierárquica, capaz de suportar grandes quantidades de informação e com uma grande capacidade de procura de informação. Em 1988, o serviço denominado X.500 foi apresentado junto com um conjunto de recomendação e das normas ISO 9594 que supria essas necessidades.

O X.500 especificava que a comunicação entre o cliente e o servidor do Diretório usava o Directory Access Protocol (DAP) que era executado sobre a pilha de protocolos do modelo Open Source Initiative (OSI). Por causa do X.500 ser muito complexo, os pesquisadores da Universidade de Michigan a criaram um servidor Lightweight Directory Access Protocol (LDAP), o slapd, que atuava diretamente sobre o TCP/IP, evitando o overhead das camadas superiores da pilha de protocolos OSI. A OpenLDAP Foundation disponibiliza uma implementação Open Source do Serviço de Diretório LDAP, que inclui os módulos: slapd, slurpd, bibliotecas que implementam o protocolo LDAP, utilitários, ferramentas e exemplos de clientes LDAP. No LDAP a maioria dos elementos de dados são representados como cadeias de caracteres.

## Características

### Diretório
Diferente do significado usual de diretório (pastas de um disco rígido), no LDAP, diretório é uma base de dados especializada definida de forma hierárquica, otimizado para leitura suportando métodos de pesquisa, com o propósito de obter uma resposta rápida a um grande volume de consultas e onde são armazenadas as informações estáticas de objetos. Não existem restrições quanto aos objetos que podem ser salvos em um diretório. 

### Schemas

Os schemas em LDAP permitem manter a consistência dos dados do diretório. Uma característica dos schemas é serem extensíveis e assim é possível adicionar mais atributos ou classes de acordo com as necessidades. Os schemas definem:

*    Quais as classes que podem ser inseridas num diretório;
*    Quais os atributos de uma determinada classe;
*    Os valores possíveis para os atributos;

Se um objeto não obedecer às regras do schema, este não pode ser adicionado no diretório. Por isso, cada entrada é condicionada a uma hierarquia de armazenamento dos dados na base LDAP. Isto é especificado através do Nome Distinto (Distinguished Name) (DN).

### Nome Distinto

O Nome Distinto (Distinguished Name) (DN) é usado para identificar uma entrada de forma não única num Serviço de Diretório. Os DN's são compostos por uma sequência de Nomes Distintos Relativos (Relative Distinguished Name) (RDN) e são separados por vírgulas. Por exemplo: 

    dn: uid=1050,ou=people,dc=mundotibrasil,dc=com,dc=br

### Atributos

Os atributos são identificados por um nome ou acrônimo, possuem um tipo e um ou mais valores. O tipo de atributo está associado a uma sintaxe, que define que tipo de valor pode ser armazenado no atributo. Alguns dos atributos pode ser observado na tabela a seguir:

Abreviatura |  Nome do atributo                 
------------|-------------------
dc          | domainComponent
ui          | userID 
dn          | distinguishedName
cn          | commonName
gn          | givenName
sn          | surName
o           | organizationName
ou          | organizationalUnitName
st          | stateOrProvinceName
l           | localityName