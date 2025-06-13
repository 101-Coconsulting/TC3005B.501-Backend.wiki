# Deployment Guide for Backend and Frontend

## Table of Contents
- [Backend Deployment](#backend-deployment)
  - [Prerequisites](#prerequisites)
  - [Step 1: Clone the Repository](#step-1-clone-the-repository)
  - [Step 2: Install Dependencies](#step-2-install-dependencies)
  - [Step 3: Configure Environment Variables](#step-3-configure-environment-variables)
  - [Step 4: MongoDB Installation](#step-4-mongodb-installation)
  - [Step 5: MariaDB Setup](#step-5-mariadb-setup)
  - [Step 6: Start the Backend Server with PM2](#step-6-start-the-backend-server-with-pm2)
  - [Step 7: Configure Nginx for Backend](#step-7-configure-nginx-for-backend)
  - [Automated Database Backups](#automated-database-backups)
- [Frontend Deployment](#frontend-deployment)
  - [Frontend Prerequisites](#frontend-prerequisites)
  - [Step 1: Clone the Frontend Repository](#step-1-clone-the-frontend-repository)
  - [Step 2: Install Frontend Dependencies](#step-2-install-frontend-dependencies)
  - [Step 3: Build the Frontend](#step-3-build-the-frontend)
  - [Step 4: Transfer the Build to the VM](#step-4-transfer-the-build-to-the-vm)
  - [Step 5: Move the Build to Web Server Directory](#step-5-move-the-build-to-web-server-directory)
  - [Step 6: Transfer Node Modules](#step-6-transfer-node-modules)
  - [Step 7: Start the Frontend with PM2](#step-7-start-the-frontend-with-pm2)
  - [Step 8: Configure Nginx for Frontend](#step-8-configure-nginx-for-frontend)
- [SSL Certificate Setup](#ssl-certificate-setup)
  - [Step 1: Configure Domain Resolution](#step-1-configure-domain-resolution)
  - [Step 2: Install mkcert](#step-2-install-mkcert)
  - [Step 3: Generate Certificates](#step-3-generate-certificates)
  - [Step 4: Share Root Certificate from Backend to Frontend](#step-4-share-root-certificate-from-backend-to-frontend)
  - [Step 5: Add Backend Certificate as Trusted on Frontend](#step-5-add-backend-certificate-as-trusted-on-frontend)
- [Verification](#verification)

## Backend Deployment

### Prerequisites
- Node.js installed on the VM
- MariaDB installed and configured in the VM you are using for it
- MongoDB installed and configured in the VM you are using for it
- Git installed

### Step 1: Clone the Repository
```bash
git clone https://github.com/101-Coconsulting/TC3005B.501-Backend.git
cd TC3005B.501-Backend
```

### Step 2: Install Dependencies
```bash
npm install
# or if using pnpm
pnpm install
```

### Step 3: Configure Environment Variables
Create a `.env` file based on the `.env.example` template:
```bash
cp .env.example .env
```

Edit the `.env` file with your specific configuration:
```
# Server Configuration
PORT=3000
NODE_ENV=production

# Database Configuration
DB_HOST=localhost # This should be your public MongoDB ip if using another VM
DB_PORT=3006 # Usually set by default in mysql servers
DB_NAME=travel_management
DB_USER=your_username
DB_PASSWORD=your_password

# JWT Configuration
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=1d

# MongoDB Configuration
MONGO_URI=mongodb://localhost:27017

#Keys to be replaced with the keys uploaded to the sharepoint
#For the time-being feel free to add any string with that length
AES_SECRET_KEY = <32 character key>
AES_IV = <16 character key>

# Use the email credentials that you use to send notifications here
MAIL_USER=test.mail@outlook.com
MAIL_PASSWORD=password
```

### Step 4: MongoDB Installation
Install MongoDB on your server (if you are using multiple vms do it in the one you will use for file storage):

```bash
sudo apt update
sudo apt install mongodb
```

> Note: If you encounter issues with the standard installation, refer to the `mongodb_installation.md` file in the root of the repository for detailed instructions.

Verify MongoDB is running:
```bash
systemctl status mongod
```

If not running, start it:
```bash
systemctl start mongod
```

### Step 5: MariaDB Setup
First, make sure mariadb is installed. (Again, this should be done in the VM you plan to have your relational database in)

Usually, you can use `sudo apt update` then `sudo apt install mariadb` to do this. You can also follow the instructions in the `README.md` file in the root of the TC3005B.501-Backend repository to secure your mariadb installation.

Once you are done setting this up, in the VM with your backend ,follow the database setup instructions:

```bash
# For database with dummy data
npm run dummy_db
# OR
node database/config/dev_db.js

# For empty database setup
npm run empty_db
# OR
node database/config/init_db.js
```

### Step 6: Start the Backend Server with PM2
Install PM2 if not already installed:
```bash
npm install -g pm2
```

Start the server:
```bash
pm2 start app.js --name "backend-api"
```

Monitor the server:
```bash
pm2 list
pm2 logs
```

Set PM2 to start on system boot:
```bash
pm2 startup
pm2 save
```

### Step 7: Configure Nginx for Backend
Install Nginx:
```bash
sudo apt install nginx
```

Create a new Nginx configuration:
```bash
sudo nano /etc/nginx/sites-available/backend
```

Add the following configuration:
```nginx
server {
    listen 443 ssl;
    server_name sorganeil.com;

    ssl_certificate /path/to/sorganeil.com.pem;
    ssl_certificate_key /path/to/sorganeil.com-key.pem;

    location / {
        proxy_pass https://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Create a symbolic link to enable the site:
```bash
sudo ln -s /etc/nginx/sites-available/backend /etc/nginx/sites-enabled/
```

Test the Nginx configuration:
```bash
sudo nginx -t
```

```bash
sudo systemctl restart nginx
```

### Automated Database Backups

If you want to automate backups locally or in a separate vm, refer to the [`/backup_scripts`](https://github.com/101-Coconsulting/TC3005B.501-Backend/backup_scripts/BACKUP_SETUP.md) directory.

## Frontend Deployment

### Frontend Prerequisites
- Node.js installed on the VM
- Nginx installed
- Git installed

### Step 1: Clone the Frontend Repository
```bash
git clone https://github.com/your-organization/frontend-repo.git
cd frontend-repo
```

### Step 2: Install Frontend Dependencies
```bash
npm install
```

### Step 3: Build the Frontend
```bash
npm run build
```

### Step 4: Transfer the Build to the VM
From your local machine:
```bash
scp -r dist/ astro@172.16.61.105:/home/astro/
```

### Step 5: Move the Build to Web Server Directory
On the VM:
```bash
sudo mv dist/ /var/www/html
```

### Step 6: Transfer Node Modules
If you need to transfer node modules:
```bash
sudo mv node_modules/ /var/www/html/dist/
```

### Step 7: Start the Frontend with PM2
```bash
pm2 start dist/server/entry.mjs --name "astro-app"
```

Monitor the process:
```bash
pm2 list
pm2 logs
```

### Step 8: Configure Nginx for Frontend
Navigate to the Nginx configuration directory:
```bash
cd /etc/nginx/sites-available/
```

Create a new configuration file:
```bash
sudo nano astroServer
```

Add the following configuration:
```nginx
server {
    listen 443 ssl;
    server_name 101coconsulting.cloud;

    ssl_certificate /path/to/101coconsulting.cloud.pem;
    ssl_certificate_key /path/to/101coconsulting.cloud-key.pem;

    location / {
        proxy_pass http://localhost:4321;  # Adjust port if needed
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Test the Nginx configuration:
```bash
sudo nginx -t
```

Restart Nginx:
```bash
sudo systemctl restart nginx
# If not active, start it:
sudo systemctl start nginx
```

## SSL Certificate Setup

### Step 1: Configure Domain Resolution
On both VMs and your local machine, add domain entries to the hosts file:
```bash
echo "172.16.61.110 sorganeil.com" | sudo tee -a /etc/hosts
echo "172.16.61.105 101coconsulting.cloud" | sudo tee -a /etc/hosts
```

### Step 2: Install mkcert
```bash
sudo apt install libnss3-tools -y
curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"
chmod +x mkcert-v*-linux-amd64
sudo mv mkcert-v*-linux-amd64 /usr/local/bin/mkcert
mkcert -install
```

### Step 3: Generate Certificates
On the backend VM:
```bash
mkcert sorganeil.com 172.16.61.110
```

On the frontend VM:
```bash
mkcert 101coconsulting.cloud 172.16.61.105
```

### Step 4: Share Root Certificate from Backend to Frontend
On the backend VM, find the root certificate:
```bash
mkcert -CAROOT
```

Transfer the certificate to the frontend VM:
```bash
scp /home/backendAPI/.local/share/mkcert/rootCA.pem astro@172.16.61.105:/home/astro/
```

### Step 5: Add Backend Certificate as Trusted on Frontend
On the frontend VM:
```bash
cd
sudo cp rootCA.pem /usr/local/share/ca-certificates/mkcert-ca.crt
sudo update-ca-certificates
```

## Verification
- Backend should be accessible at https://sorganeil.com
- Frontend should be accessible at https://101coconsulting.cloud
- Both should have valid SSL certificates and secure connections