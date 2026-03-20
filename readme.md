1. Les fichiers de configuration d’Apache sous Linux Debian sont stockés dans le répertoire `/etc/apache2/`.

2. Le fichier de configuration de chaque site activé se trouve dans le dossier `/etc/apache2/sites-enabled/`.

3. Le fichier `index.html` de la page par défaut est stocké dans le dossier `/var/www/html/`.

4. Le fichier `000-default.conf` se trouve dans le dossier `/etc/apache2/sites-available/`.

5. La commande `a2ensite` permet d’activer un site en créant un lien symbolique du fichier de configuration du site depuis `sites-available` vers `sites-enabled`.

6. Il faut modifier la directive `DocumentRoot` dans le fichier de configuration du site pour pointer vers `/var/www/monSite`.

7. Pour définir l’écoute sur une adresse IP spécifique, il faut modifier la ligne `<VirtualHost *:80>` en `<VirtualHost 145.236.78.9:80>`.

8. Pour définir l’écoute sur un port spécifique, il faut modifier la ligne `<VirtualHost *:80>` en `<VirtualHost *:8085>`.

9. Il faut également modifier le fichier `/etc/apache2/ports.conf` pour ajouter ou modifier la directive `Listen 8085`.
