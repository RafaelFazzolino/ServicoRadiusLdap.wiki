Primeiramente, para instalar o OpenLdap, execute:

```ruby
$ apt-get update
$ apt-get install slapd ldap-utils
```

Para verificar se tudo ocorreu como planejado, execute o seguinte comando:

```ruby
$ ldapsearch -Y EXTERNAL -H ldapi:// -b cn=config
```

Deve ser apresentado algo como:

[[File:InstalouLdap.png|thumb|install ldap]]