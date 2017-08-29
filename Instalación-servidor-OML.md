# Guía de configuración del backend OML

## Instalación del SO y dependencias

He usado la ultima versión estable de Debian (actualmente la 8.7.1)

[debian-8.7.1-i386-CD-1.iso](http://cdimage.debian.org/debian-cd/current/i386/iso-cd/debian-8.7.1-i386-CD-1.iso)


### Instalación de la base de datos PostgreSQL

`echo 'deb http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main' >> /etc/apt/sources.list.d/pgdg.list`

`wget https://www.postgresql.org/media/keys/ACCC4CF8.asc`

`apt-key add ACCC4CF8.asc`

`apt-get update`

`apt-get install -y postgresql-9.3`

### Instalación de OML2Server

Añadimos el repositorio que se proporciona en la [página oficial de OML](https://mytestbed.net/projects/oml/wiki/Installation#Debian-FedoraCentOS)

`echo 'deb http://download.opensuse.org/repositories/devel:/tools:/mytestbed:/stable/Debian_7.0/ /' >> /etc/apt/sources.list.d/oml2.list`

`wget http://download.opensuse.org/repositories/devel:tools:mytestbed:stable/Debian_7.0/Release.key`

`apt-key add - < Release.key`

`apt-get update`

`apt-get install -y oml2 oml2-generator oml2-apps`

Configuramos el servidor OML para usar el usuario 'test' con la contraseña 'test:

`echo 'OPTS="$OPTS --backend postgresql --pg-host=localhost --pg-port=5432 --pg-user=test --pg-pass=test"' >> /etc/default/oml2-server`

Configuramos la base de datos:

`echo "host all all  0.0.0.0/0 md5" >> /etc/postgresql/9.3/main/pg_hba.conf`

`echo "listen_addresses='*'" >> /etc/postgresql/9.3/main/postgresql.conf`

Iniciamos la base de datos y creamos el usuario que usará OML2Server (test:test):

`service postgresql start`

`su postgres sh -c "createdb omldb"`

`su postgres sh -c "createuser --no-superuser --createdb --no-createrole test"`

`su postgres sh -c "psql -c \"ALTER USER test WITH PASSWORD 'test';\" "`

### Instalación de NGINX + PHP-FPM

`apt install nginx php5-fpm php5-pgsql`

Configuramos NGINX

Editamos '/etc/nginx/sites-enabled/default':

```
server {
        listen   80;


        root /usr/share/nginx/www;
        index index.php index.html index.htm;

        server_name localhost;

        location / {
                try_files $uri $uri/ =404;
        }

        error_page 404 /404.html;

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
              root /usr/share/nginx/www;
        }

        # pass the PHP scripts to FastCGI server listening on /var/run/php5-fpm.sock
        location ~ [^/]\.php(/|$) {
                try_files $fastcgi_script_name =404;
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                set $path_info $fastcgi_path_info;
                fastcgi_param PATH_INFO $path_info;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;

        }

        location ~ /\.ht {
        deny all;
    }

}
```

Copiamos la API "api.php" y el fichero "status.php" a la raíz de nuestro servidor (/usr/share/nginx/www):

`cd /usr/share/nginx/www`

`wget https://raw.githubusercontent.com/beakman/docker-oml2/master/api.php`

`wget https://raw.githubusercontent.com/beakman/docker-oml2/master/status.php`

Reiniciamos NGINX y los demás servicios.

**Importante:**

Editamos el fichero '/usr/share/nginx/www/api.php' con las credenciales de acceso a PostgreSQL

```
// For PostgreSQL 9 use:

$api = new PHP_CRUD_API(array(
	'dbengine'=>'PostgreSQL',
	'hostname'=>'localhost',
	'username'=>'test',
	'password'=>'test',
	'database'=>'',
	'charset'=>'UTF8'
));
$api->executeCommand();
```

## Inicialización

`oml2-server --backend postgresql --pg-host=localhost --pg-port=5432 --pg-user=oml --pg-pass=tester --oml-domain pfc --oml-id euler`