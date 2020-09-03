```yaml
version: '3.3'

volumes:
  certificates:

services:
  # configure tomcat as the backend web application server
  tomcat:
    container_name: tomcat
    image: tomcat:9-jdk11
    depends_on:
      - mysql
    network_mode: "host"
#    ports:
#      - "80:8080"
#      - "443:8443"
    environment:
      - BASE_DIR=/var/local/auditor
      - TZ=Australia/Melbourne
      - SMTP_SERVER=${SMTP_SERVER}
      - SMTP_SERVER_PORT=${SMTP_SERVER_PORT}
      - DB_USERNAME=${DB_USERNAME}
      - DB_PASSWORD=${DB_PASSWORD}  # needs to be set in the host environment.
      - DB_SCHEMA=${DB_SCHEMA}
      - DB_HOST=${DB_HOST}
      - DB_PORT=${DB_PORT}
    volumes:
      - /opt/tomcat/config/context.xml:/usr/local/tomcat/conf/context.xml
      - /opt/tomcat/config/server.xml:/usr/local/tomcat/conf/server.xml
      - /opt/tomcat/webapps:/usr/local/tomcat/webapps
      - /opt/auditor/config:/var/local/auditor/config
      - /var/log/tomcat/auditor:/usr/local/auditor/logs

    logging:
      driver: "journald"


  
  # Nginx with Lets Encrypt
  nginx-le:
    container_name: nginx-le
    image: noojee/nginx-le:latest
    restart: on-failure
    ports:
      - "80:80"
      - "443:443"
    network_mode: "host"
    environment:
      HOSTNAME: ${HOSTNAME} 
      DOMAIN: ${DOMAIN}
      TLD: ${CERT_TLD}  
      EMAIL_ADDRESS: "me@acme.com.au"
      DOMAIN_WILDCARD: "false"
      AUTO_ACQUIRE: "true"
      PRODUCTION: "false" # changed to true to get a live certificate
      AUTH_PROVIDER: "cloudflare"
      AUTH_PROVIDER_TOKEN: ${CLOUDFLARE_API_TOKEN}
      AUTH_PROVIDER_EMAIL_ADDRESS: ${CLOUDFLARE_EMAIL}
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