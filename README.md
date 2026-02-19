# Travel-Memory-Application-
Travel-Memory-Application
This is for Travel Memory Application Deployment testing

**Overview**
TravelMemory is a full-stack MERN application deployed on AWS infrastructure using scalable architecture principles. The application is distributed across multiple EC2 instances with load balancing, reverse proxy routing, and a custom domain integrated via Cloudflare.

**Tech Stack**
1-Frontend - React
2-Backend - Node.js
3- Database - MongoDB Atlas
4- Infrastructure - AWS EC2
5- Proxy - Nginx
6- DNS - Cloudflare
7- SSL - Custom Python HTTPS Script

**Deployment Procedure**
1- Create first EC2 Instance Backend Server with below specifications

a-Choose the 't2.micro' instance type.

b-Ensure the default VPC and public subnet are selected.

c-Add 8 GB of storage for the instance.

<img width="1202" height="570" alt="image" src="https://github.com/user-attachments/assets/c9f9c71c-b1df-4e6e-8418-472e7282c5a8" />


2- Create an Image from AMI using first EC2 Server

<img width="1254" height="453" alt="image" src="https://github.com/user-attachments/assets/08a5ba98-deae-4077-9a1d-e9e425807005" />

3- Now create second EC2 Instance using AMI

<img width="1240" height="450" alt="image" src="https://github.com/user-attachments/assets/ac2547f5-1cfe-4d04-8355-5e37cdff9bab" />

4- Clone Repository in both the Instances git clone https://github.com/UnpredictablePrashant/TravelMemory.git cd TravelMemory

5- Backend Deployment

Navigate to backend EC2 Server:
        cd backend
        install nodejs
        install npm

6-Check if nodejs and npm installed correctly.
        nodejs -v
        npm -v
7-Create .env file to store the Access key for MongoDB
        MONGO_URI=<MongoDB connection-string>
        PORT=3001

8-Add the port in Security Group or the server will not run.

9-Start server:
        node index.js
10- Now the server is running on publicIp with port:3001

<img width="825" height="111" alt="image" src="https://github.com/user-attachments/assets/15a78da4-e3b6-4095-b8d6-2d5a4891b04b" />

11- Frontend Deployment
Navigate to frontend EC2 Server:

    cd frontend
    install nodejs
    install npm
12-Check if nodejs and npm installed correctly.
    nodejs -v
    npm -v
13-Create .env file to access backend server

    REACT_APP_BACKEND_URL=http://<BACKEND-IP>
14- Nginx Reverse Proxy Setup
    Install nginx:

sudo apt update sudo apt install nginx -y

15-Create config:

sudo nano /etc/nginx/sites-available/default


server {
    listen 80;

    location / {
        proxy_pass http:<Your Public IP>:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
Enable config:

sudo nginx -t sudo systemctl restart nginx

16- Now go to Coudflare and add the Domain name to your Ip. Now update nginx config file with the DNS name.

server {
    listen 80;
    server_name <your Domain Name>;
    location / {
        proxy_pass http:<Your Public IP>:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
Enable config:

sudo nginx -t sudo systemctl restart nginx

17-Now run the frontend application

    npm start
18- Check with domain name image
<img width="1225" height="383" alt="image" src="https://github.com/user-attachments/assets/25361884-64bf-4bd5-8d20-fe81b3703079" />

19- Now add SSL certificate to the Applictaion using certbot
    install certbot python3-cerbot-nginx -y
    certbot --nginx -d <your Website Name>
    
It will atomatically install certifiate to nginx.
<img width="1056" height="477" alt="image" src="https://github.com/user-attachments/assets/cbfb45c8-bce2-4bf7-a576-d34847ef1c08" />

Draw.io Architecture:
<img width="1222" height="693" alt="image" src="https://github.com/user-attachments/assets/8c07fbdb-bd9f-4f2a-82d5-8a05e887f949" />


