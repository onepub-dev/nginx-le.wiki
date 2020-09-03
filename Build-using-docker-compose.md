The following example docker-compose.yaml shows Nginx-LE paired with a tomcat java server as the backend Web Application Server.

It also assumes that you are running a local mail server on port 1025.



```yaml
version: '3.3'

volumes:
  certificates:

services:
  # configure tomcat as the backend web application server
  tomcat:
    container_name: tomcat
    image: tomcat:9-jdk11
    network_mode: "host"
    environment:
      - BASE_DIR=/var/local/myapp
      - TZ=Australia/Melbourne
      - SMTP_SERVER="localhost"
      - SMTP_SERVER_PORT="1025"
    volumes:
      - /opt/tomcat/config/context.xml:/usr/local/tomcat/conf/context.xml
      - /opt/tomcat/config/server.xml:/usr/local/tomcat/conf/server.xml
      - /opt/tomcat/webapps:/usr/local/tomcat/webapps
      - /var/log/tomcat/mylogs:/usr/local/mylogs/logs
    logging:
      driver: "journald"

  # Nginx-LE configuration
  nginx-le:
    container_name: nginx-le
    image: noojee/nginx-le:latest
    restart: on-failure
    ports:
      - "80:80"
      - "443:443"
    network_mode: "host"
    environment:
      HOSTNAME: developer1
      DOMAIN: "acme.com.au"
      TLD: "com.au"
      EMAIL_ADDRESS: "me@acme.com.au"
      DOMAIN_WILDCARD: "false"
      AUTO_ACQUIRE: "true"
      PRODUCTION: "false" # changed to true to get a live certificate
      AUTH_PROVIDER: "cloudflare"
      AUTH_PROVIDER_TOKEN: "XXXXXXX"
      AUTH_PROVIDER_EMAIL_ADDRESS: "me@acme.com.au"
      EMAIL_ADDRESS: "me@acme.com.au"
      SMTP_SERVER: "localhost"
      SMTP_SERVER_PORT: "1025"
      DEBUG: "false"
    volumes:
      - certificates:/etc/letsencrypt
      - /opt/nginx/include:/etc/nginx/include
    logging:
      driver: "journald"
  
```

On your host you need to create the following files in /opt/nginx/include

tomcat.location
```
location / {
      	#try_files $uri $uri/ =404;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_redirect off;
        proxy_max_temp_file_size 0;
        proxy_pass http://tomcat/;
        proxy_read_timeout 300;
}
```

tomcat.upstream
```
upstream tomcat {
    server localhost:8080 fail_timeout=0;
}

```

Now you are ready to start you container:

```
docker compose up
```


