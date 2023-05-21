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
`keepalive_requests 5000;`
value can be higher than 5000

Test the configuration
`sudo nginx -t`

Apply the config
`sudo systemctl restart nginx`
