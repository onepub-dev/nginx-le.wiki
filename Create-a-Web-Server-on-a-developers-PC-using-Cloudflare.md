This guide assumes:

You have a domain hosted by cloudflare and you have creaeted an A record for 'developer1.acme.org.au'.

domain: acme.org.au

hostname: developer1

cloudflare api token: XXXXXXX

cloudflare email: my@acme.org.au

Your web application server:
* Is running on your local PC.
* listens for HTTP requests on port 8080

Your are running mailhog on your local machine to capture email messages.
[Mailhog](https://github.com/mailhog/MailHog)

## Install Dart:

[Dart Install Guide](https://dart.dev/get-dart)

Now install nginx-le

```bash
pub global activate nginx_le
```

## Obtain a cloudfare api token for your domain.

[Cloudflare api tokens](https://developers.cloudflare.com/api/tokens/create)

When creating a token use the 'Edit zone DNS' template.

## Configure your Nginx-LE server


```base
nginx-le config

Nginx-LE config Version:2.1.2

The server's FQDN (e.g. www.microsoft.com)
FQDN:  developer1.acme.org.au

The servers top level domain (e.g. com.au)
TLD: org.au 

Select the visibility of your Web Server
  1) public
  2) private
Mode: [2]  

Select the visibility of your Web Server
  1) public
  2) private
Mode: [2] 

Only select wildcard if the system has multiple fqdns.
  1) FQDN
  2) Wildcard
Certificate Type: 1 

During testing please select "staging"
  1) production
  2) staging
Certificate Type: 2

Select the Auth Provider
  1) Cloudflare DNS Auth Provider
  2) Namecheap DNS Auth Provider
Content Provider: 1

Cloudflare API Token: XXXXX

Cloudflare API Email Address: my@acme.org.au

Select the Content Provider
  1) custom       - Custom .location and .upstream files.
  2) generic      - Generic HTTP appplication server.
  3) static       - Static HTML content from a local directory.
  4) tomcat       - Tomcat web application server.
Content Provider: 2

Web Application Server details
FQDN of web application server: localhost
TCP Port of web application server: 8080

Location of nginx include files
Host directory for generated tomcat `.location` and `.upstream` files: /opt/nginx/include

Start the container in Paused mode to diagnose problems (y/N): n

Errors are notified via email
Email Address: my@acme.org.au
SMTP Server: localhost
SMTP Server port: 1025

Select the method you will use to start Nginx-LE
  1) nginx-le
  2) docker start/run
  3) docker-compose
Start Method: 1

Select the image to utilise.
  1) 610205afaea5 - noojee/nginx-le:2.1.1
 
Image: 1
Configuration saved.
Creating container from Image noojee/nginx-le:latest.
Container created.
Use nginx-le start to start the container
```

To start your new Nginx-LE container:

```bash
nginx-le start
```

To view the logs:

```bash
nginx-le logs
```


