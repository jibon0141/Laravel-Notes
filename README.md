## Project Cloing From Git And Setup In Local

```bash
# 1. Clone the repository
git clone <repository-url>

# 2. Go to project folder
cd project-folder

# 3. Copy environment file
cp .env.example .env

# 4. Install PHP dependencies
composer install

composer update(optional)

# 5. Generate application key
php artisan key:generate

# 6. Create database manually (via phpMyAdmin)

# 7. Run migrations
php artisan migrate

# 8. Seed database (optional)
php artisan db:seed

# 9. Link storage
php artisan storage:link

# 10. Run the server
php artisan serve
```

## Locally Project Hosting Command

```bash
* php artisan serve --port=8000 --host=0.0.0.0
```

## Check IP

```bash
* ipconfig
* Ip will show like -> 192.168.0.210
```

## Local Server Link(Combination Of My Ip & Server Port)

```bash
* Link: 192.168.0.210:8000
```
Note: Accessable from any device under same network (same router).

## If Project Have alpine,react or vue Dependencies (Then Run This Extra Command)

```bash
# Install Node dependencies
npm install

# (Optional) Update packages
npm update

# Run development build
npm run dev

# OR production build
npm run build
```
## General SSH Commands

```bash

# See the SSH Connections
cat ~/.ssh/config

# To edit the SSH connection
nano ~/.ssh/config

# To open it at the note pad
notepad ~/.ssh/config

```

## SSH Configuration And Connect to Server

```bash
# See if SSH key generated or not
ls -la ~/.ssh

# If SSH is key is not generated (Optional)
ssh-keygen -t ed25519  (It will generate your SSH credential)

# Copy the public key
cat ~/.ssh/id_ed25519.pub

# Add the Public Key to the Server (Shared Hosting)

Method A — Using the cPanel UI:

* Go to cPanel → SSH Access → Manage SSH Keys → Import Key.
* Enter any name in the Key Name field and paste the copied public key into the Public Key field. Leave the Private Key field empty, then click Import.
* Go back to Manage SSH Keys, find the imported key, click Manage next to it, and then click Authorize.

Method B — Using cPanel Terminal (If Available)

mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "YOUR_COPIED_PUBLIC_KEY" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

Note: Follow any of thsese two method.

# Set Up an SSH Shortcut in Your Local ~/.ssh/config (Optional, but Recommended)
First, check your existing SSH configuration:
cat ~/.ssh/config

To add a new server, open the configuration file using notepad ~/.ssh/config (or nano ~/.ssh/config) and add the following configuration:
Host myserver
    HostName your_cpanel_hostname
    User your_cpanel_username
    Port your_ssh_port
    IdentityFile ~/.ssh/id_xxxxxx
    IdentitiesOnly yes
```

## Project Deployment To Live Server Through Git

If SubDomain / Addon Domain then procedure is:

```bash
## Create Folder

* CPanel->Terminal->Run command->xyz.com
Note: Better to use full website name as folder name.
```

> [!WARNING]
> **Note:** Process is same for SubDomain and Addon Domain but for SubDomain it links under a main Domain. Based on your project follow any of this 2 bellow process.

```bash
## Create SubDomain

* CPanel->Domains->create a new domain
* Enter domin name like this: subdomain.maindomain.com/in/xyz
* Do not check share document root as it will select the main Domain and this SubDomain will open the main domain website.
* Select or enter the root path of the created folder earlier. (that means this SubDomain is linked with that folder path).

```

```bash
## Create Addon Domain

* CPanel->Domains->create a new domain
* Enter domin name like this: addondomain.com/in/xyz
* Do not check share document root as it will select the main Domain and this SubDomain will open the main domain website.
* Select or enter the root path of the created folder earlier. (that means this SubDomain is linked with that folder path).
```

```bash
## Create Database For The Project

* CPanel->Database Wizard->Create Database
* At notepad save the database name,user name and password for later use.
```
Note: Better to use the domain name (domain_db)

```bash
### Create Git Repository

* Cpanel->Git->create
* Toggle off the clone a repository-> repository path -> repository name-> create.
* Copy the path and connect to local project.(Using git bash at local)
```

```bash
### 
```

