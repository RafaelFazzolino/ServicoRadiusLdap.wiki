Para instalar o freeRadius, execute:

```ruby
$ apt-get install freeradius
$ apt-get install freeradius-ldap
```

Para configurá-lo vamos precisar editar alguns arquivos de configuração padrão do freeRadius. Primeiramente, edite o arquivo `/etc/freeradius/clients.conf`, adicionando os clientes ou as sub-redes, assim como a senha para comunicação com este servidor:

```ruby
client 192.168.0.0/16 {
secret = testing123
shortname = unb
nastype = other
}
```

Exemplo:

![](http://imgur.com/y4xklfF.jpg)

Edite no arquivo `/etc/freeradius/modules/ldap`, adicionando a configuração do ldap:

```ruby
ldap {
    server = "localhost"
    identity = "cn=admin,dc=example,dc=com"
    password = admin
    basedn = "dc=example,dc=com"
    set_auth_type = yes
}
```

Exemplo:

![](http://imgur.com/AAlMrWE.jpg)

Edite no arquivo `etc/freeradius/eap.conf`, na seção `eap`:

```ruby
default_eap_type = peap
```

Na seção `peap`:

```ruby
copy_requests_to_tunnel=yes
use_tunneled_reply=yes
```

Edite o arquivo `/etc/freeradius/sites-available/default`, na seção `authorize` descomente:

```ruby
ldap
```

Na seção `authentication`, descomente:

```ruby
Auth-Type LDAP {
    ldap
}
```

E descomente e suba o `eap`, deixando-o antes do código apresentado acima.

No arquivo `/etc/freeradius/sites-available/inner-tunnel` na seção `authorize` descomente:  

```ruby
ldap
```

Na seção `authentication`, descomente:  

```ruby
Auth-Type LDAP {
    ldap
}
```

Feito tudo isso, vamos testar. Para isso, utilizaremos dois terminais, um que ficará aguardando a conexão e o outro que será o cliente tentando acesso. No primeiro terminal, execute:

```ruby
$ freeradius -X
// (se houver algum erro, tente:)
$ service freeradius stop
```

No segundo terminal, execute:

```ruby
$ radtest rafael pass localhost 1812 testing123
```

O resultado deve ser algo como:

![](http://imgur.com/CAxmoAD.jpg)

