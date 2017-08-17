Além da instalação de Nginx já descrita (ou use [esse tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-in-ubuntu-16-04)), foi seguido a risca esse tutorial 

https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lemp-on-ubuntu-16-04

----

RESUMO
Depois que Nginx e o basico em ordem.

```sh
service nginx restart
apt update
apt install php-curl php-gd php-mbstring php-mcrypt php-xml php-xmlrpc
service php7.0-fpm restart
#
cd /tmp
curl -O https://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
cp /tmp/wordpress/wp-config-sample.php /tmp/wordpress/wp-config.php
mkdir /tmp/wordpress/wp-content/upgrade
#
```
.. conforme o site, ex. MyDomain

```
cp -a /tmp/wordpress/. /var/www/MyDomain
```
Conforme o user utilizado

chown -R sammy:www-data /var/www

find /var/www/ -type d -exec chmod g+s {} \;
chmod g+w /var/www/MyDomain/wp-content/
chmod -R g+w /var/www/MyDomain/wp-content/themes
chmod -R g+w /var/www/MyDomain/wp-content/plugins
```

See rest at section "Setting up the WordPress Configuration File"

PS: vale a pena usar https://api.wordpress.org/secret-key/1.1/salt/
