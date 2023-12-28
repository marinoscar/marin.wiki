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

Details for .NET 6 [here](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-2204)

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
      # IMPORTANT App server url, needs to match with the configuration of the dotnet server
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

# Create Package for Publishing
On Visual Studio create a publish for the local file with the following configuration
```
Delete existing files: true
Configuration: Release
Target Framework: net6.0
Target Runtime: linux-x64
```

Copy all of the files to the destination for example `/var/www/example.com`

# Create the .NET Service
Here are details on [how to do it](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-7.0&tabs=linux-ubuntu#create-the-service-file)
Run the command to create a service file

`sudo nano /etc/systemd/system/example-app.service`

In the editor create the following configuration
```bash
[Unit]
Description=Marin App Runing on Linux

[Service]
# Update with working directory
WorkingDirectory=/var/www/example.com
# Update with DLL entry point
ExecStart=/usr/bin/dotnet /var/www/example.com/example-app.dll
Restart=always
# Restart service after 10 seconds if the dotnet service crashes:
RestartSec=10
KillSignal=SIGINT
# This is how the app will be identified in the logs
SyslogIdentifier=dotnet-example
User=www-data
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_PRINT_TELEMETRY_MESSAGE=false
# This section is important to make sure you don't have conflicts with other apps running in the server
Environment=ASPNETCORE_HTTPS_PORT=5001
Environment=ASPNETCORE_URLS=http://localhost:5000;https://localhost:5001

[Install]
WantedBy=multi-user.target

```

After validate the service is operatinal

Enable service

`sudo systemctl enable example-app.service`

Start Service 

`sudo systemctl start example-app.service`


Verify status

`sudo systemctl status example-app.service`


View Logs

`sudo journalctl -fu example-app.service --since "2016-10-18" --until "2016-10-18 04:00"`

**Application should be ready to run**

# Redeploy the application

Stop NGINX

`sudo systemctl stop nginx`

Stop Service: `sudo systemctl stop example-app.service`

Check status: `sudo systemctl status example-app.service`

Delete all of the files in the dir `/var/www/example.com`
`sudo rm -rf *`

Update Service 

`sudo nano /etc/systemd/system/example-app.service`

Reload service
`sudo systemctl daemon-reload`

Start Service 
`sudo systemctl start example-app.service`

Verify status
`sudo systemctl status example-app.service`

Restart the server: `sudo systemctl restart nginx && sudo nginx -s reload`

