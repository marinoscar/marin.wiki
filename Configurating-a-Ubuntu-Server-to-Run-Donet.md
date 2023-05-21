# Update the Ubuntu Instance
`sudo apt update`

`sudo apt list –upgradable`

# Install NGINX
`sudo apt install nginx`

`sudo systemctl status nginx`

`sudo systemctl start nginx`

## Update the configuration for performance
Edit the main config file
`sudo nano /etc/nginx/nginx.conf`

Add the following value inside of the `http{...}` block
```bash
keepalive_requests 5000;
map $http_connection $connection_upgrade {
    "~*Upgrade" $http_connection;
    default keep-alive;
  }
 upstream backend {
    # App server 1
    server localhost:5000;
    # App server 2
    server localhost:5002;
    ip_hash;
  }
```


value can be higher than 5000

Test the configuration
`sudo nginx -t`

Apply the config
`sudo systemctl restart nginx`

# Install .NET on Ubuntu
Follow the instructions on [this article](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu#im-using-ubuntu-2210-or-2304-and-i-only-need-net-60-or-net-70)

# Configure NGINX
Create separate configuration files for each website in the `/etc/nginx/sites-available/` directory. You can use any descriptive name for the configuration file, such as example.com.conf. For example:

`sudo nano /etc/nginx/sites-available/example.com.conf`

In each configuration file, define the `server{...}` block for the respective website. 

Here's a basic example
```bash
  server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;
    index index.html;

    # Configure the SignalR Endpoint
    location / {
      # App server url
      proxy_pass http://localhost:5000;

      # Configuration for WebSockets
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection $connection_upgrade;
      proxy_cache off;
      # WebSockets were implemented after http/1.0
      proxy_http_version 1.1;

      # Configuration for ServerSentEvents
      #proxy_buffering off;

      # Configuration for LongPolling or if your KeepAliveInterval is longer than 60 seconds
      proxy_read_timeout 100s;

      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }
```
Create a symbolic link to enable each website's configuration file in the `/etc/nginx/sites-enabled/` directory. Use the ln command to create the link. For example:

`sudo ln -s /etc/nginx/sites-available/example.com.conf /etc/nginx/sites-enabled/`

Repeat steps 1-3 for each website you want to configure, creating separate configuration files and symbolic links for each.

Test the Nginx configuration to ensure there are no syntax errors:

`sudo nginx -t`

If the test is successful, restart Nginx to apply the new configuration:

`sudo systemctl restart nginx`

# Enable SSL with Let's encrypt
Details of how to do it are on [this article](https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/)

Here are the steps:

`sudo apt-get install certbot`

`sudo apt-get install python3-certbot-nginx`

Run the commands to create the certificate based on the configuration above
`sudo certbot --nginx -d example.com -d www.example.com`

Configure the certs to be renewed automatically
`crontab -e`

`0 12 * * * /usr/bin/certbot renew --quiet`

