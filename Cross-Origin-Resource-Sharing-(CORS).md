CORS is an alternative to JSONP that allows secure cross-origin AJAX requests. See http://enable-cors.org for details.

For Open Siddur, we are using nginx as a proxy server, routing port 80 to port 8080, which is where eXist is listening.

The nginx site (in the `/etc/nginx/sites-enabled` directory) configuration file is:

    server {
        listen   80;
        server_name  dev.jewishliturgy.org;

        access_log  /var/log/nginx/access.log;

        location / {
                if ($request_method = 'OPTIONS' ) {
                      add_header Access-Control-Allow-Origin "*"; # <- needs to be updated
                      add_header Access-Control-Allow-Methods "GET, PUT, POST, DELETE, OPTIONS";
                      add_header Access-Control-Allow-Headers "Authorization"; 
                      add_header Access-Control-Allow-Credentials "true";    
                      add_header Content-Length 0;
                      add_header Content-Type text/plain;
                      return 200;
                    }
                proxy_pass      http://localhost:8080;
                include         /etc/nginx/conf.d/proxy.conf;
                add_header 'Access-Control-Allow-Origin' '*';
                add_header 'Access-Control-Allow-Credentials' 'true';
                add_header 'Access-Control-Allow-Headers' 'Content-Type,Accept,Authorization,X-HTTP-Method-Override,DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control';
                add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE';
        }
    }
