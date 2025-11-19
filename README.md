# EC2
- Launch a new instance
- Give a name 
- Select an OS
- Select size
- Create a new Key pair
- Select Size
- Allow traffic on http/https
## SSH into server
- Give ssh key permissions
chmod 700 kirat-class.pem

- ssh into machine
ssh -i kirat-class.pem ubuntu@ec2-65-0-180-32.ap-south-1.compute.amazonaws.com

- Clone repo
git clone https://github.com/

-  Install Node.js
https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04

-  Install all dependencies
npm install

- Start backend
node index.js

## Try hitting the server
- You have an ip/DNS that you can hit to access your ec2 server

- Try visiting the backend
your_domain:3000

Notice you can’t visit the website during this time

- Security group
You can either open port 8080, or process on port 80
Edit the inbound rules

## nginx

NGINX is open source software for web serving, reverse proxying, caching, load balancing, media streaming, and more. It started out as a web server designed for maximum performance and stability. In addition to its HTTP server capabilities, NGINX can also function as a proxy server for email (IMAP, POP3, and SMTP) and a reverse proxy and load balancer for HTTP, TCP, and UDP servers.

- Installing nginx
sudo apt update
sudo apt install nginx

- Create reverse proxy
sudo rm sudo vi /etc/nginx/nginx.conf
sudo vi /etc/nginx/nginx.conf

events {
    # Event directives...
}

http {
	server {
    listen 80;
    server_name be1.100xdevs.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
	}
}

sudo nginx -s reload

## ASG:
There are two ways you can use ASGs
- Create a EC2 instance.
- install Node.js on it https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04
- Clone the repo - https://github.com/100xdevs-cohort-2/week-22
- Create an AMI with your machine
- Create security group
- Launch template
Ref for User data - https://stackoverflow.com/questions/15904095/how-to-check-whether-my-user-data-passing-to-ec2-instance-is-working
#!/bin/bash 
export PATH=$PATH:/home/ubuntu/.nvm/versions/node/v22.0.0/bin/
echo "hi there before"
echo "hi there after"
npm install -g pm2
cd /home/ubuntu/week-22
pm2 start index.js
pm2 save
pm2 startup