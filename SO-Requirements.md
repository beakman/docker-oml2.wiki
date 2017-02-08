# OML Server configuration

### Needed for the post processing

`apt-get install python-pip python-dev libssl-dev libffi-dev postgresql-server-dev-9.3`

`pip install psycopg2 requests pyOpenSSL ndg-httpsclient pyasn1`

### Needed for the REST api

`apt-get install nginx php5-fpm php5-pgsql`

### /etc/nginx/sites-enabled/default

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

### /usr/share/nginx/www/status.php

```
<?php
header("Access-Control-Allow-Origin: *");
// get the HTTP method, path and body of the request
$method = $_SERVER['REQUEST_METHOD'];

$host = '127.0.0.1';
$port = 3003;

// print results, insert id or affected row count
if ($method == 'GET') {
        $connection = @fsockopen($host, $port);

        if (is_resource($connection))
        {
            fclose($connection);
            echo json_encode(array('status' => 'up'));
        }
        else
        {
            echo json_encode(array('status' => 'down'));
        }
}

?>
```

### /usr/share/nginx/www/api.php

[api.php](http://)