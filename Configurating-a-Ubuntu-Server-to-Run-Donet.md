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

