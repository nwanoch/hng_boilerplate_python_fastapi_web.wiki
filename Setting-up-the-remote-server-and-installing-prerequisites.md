# Introduction
To ensure our application runs smoothly, we need to set up a remote server with all the necessary prerequisites. This includes installing Git, Python, pip, and PostgreSQL. This guide walks you through each step, ensuring your server is ready for deployment.

## Server Setup
1. **Accessing the Remote Server** \
To access the remote server, you will need SSH credentials. Use the following command to connect to your server:

```sh
ssh username@your_server_ip
```
Replace `username` with your server's username and `your_server_ip` with the server's IP address.

2. **Updating the System** \
Before installing any software, it's good practice to update the system packages to their latest versions:

```sh
sudo apt update && sudo apt upgrade -y
```
3. **Installing Git** \
Git is essential for cloning the repository and managing code. Install Git and verify the version installed by using the following commands:

```sh
sudo apt install git -y
git --version
```

4. **Installing Python and pip** \
Our application is built using Python, so we need to install Python and pip (Python's package installer):

```sh
sudo apt install python3 python3-pip -y
```
Verify the installation:
```sh
python3 --version
pip3 --version
```

## PostgreSQL Setup
1. **Installing PostgreSQL** 
 PostgreSQL is our database of choice. Install PostgreSQL using the following commands:

**Add the PostgreSQL APT repository:** 
```sh
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```
**Import the repository signing key**: 
```sh
wget -qO - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```
**Update the package lists and install the latest stable version of PostgreSQL**: 
```sh
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
```
**Start and enable the postgresql service**: 
```sh
sudo systemctl start postgresql
sudo systemctl enable postgresql
```
**Check the status**: 
```sh
sudo systemctl status postgresql
```
2. **Configuring PostgreSQL** 

**Switch to the PostgreSQL user to configure the database:** 

```sh
sudo -i -u postgres 
```
**Setup Databases and Users** \
Create a new PostgreSQL user and databases for the application:

- Create a new user:

```sh
createuser <user-name> --pwprompt
```
This will prompt for the password of the new user. Enter a secure password following best practices. Replace <user-name> in the command with your desired user name.

- Create a new database:
```sh
createdb <new-db>
```
Create three databases for the dev, staging and prod respectively by replacing <new-db> with the appropriate names.
e.g 
`python_dev_db`, `python_staging_db`, `python_prod_db`

- Grant all privileges on the database to the new user:
```sh
GRANT ALL PRIVILEGES ON DATABASE <new-db> TO <user-name>;
```
Assuming username is `pythonguru`
```sh
GRANT ALL PRIVILEGES ON DATABASE python_dev_db TO pythonguru;
```
Repeat this for staging and prod databases respectively.

Exit the PostgreSQL prompt:
```sh
\q
```

## NGINX installation
Nginx is a powerful web server that will be used to serve our application and handle requests.
Install Nginx using the following command: 

```sh
sudo apt install nginx -y
```
Verify the installation: 
```sh
sudo apt install nginx -y
```
Start and enable Nginx: 
```sh
sudo systemctl start nginx
sudo systemctl enable nginx
```
Create a configuration file in the `conf.d` directory. Within this directory, the conf.d folder is often used to store additional configuration files. This is especially necessary if the server is shared between multiple teams.
```sh
sudo touch /etc/nginx/conf.d/<pythonapp.conf>
```
Replace <pythonapp.conf> with the name of the configuration file.

## RabbitMQ and Celery installation
RabbitMQ is a message broker that Celery uses to handle asynchronous tasks
Install RabbitMQ using the following commands: 
```sh
sudo apt install rabbitmq-server -y

```
Verify the installation: 
```sh
sudo systemctl status rabbitmq-server

```
Start and enable RabbitMQ: 
```sh
sudo systemctl start rabbitmq-server
sudo systemctl enable rabbitmq-server
```
Install Celery using pip: 
```sh
pip install -U celery

```

## Cloning of repo and creating of app directories
1. Create a directory named `python` and change into the directory
```sh
mkdir python
cd python
```

2. The repository should be cloned into the created directory using the following command:
```sh
git clone <repository-url>
```
Replace the <repository-url> with the github repository url of the app.
```sh
git clone https://github.com/hngprojects/hng_boilerplate_python_fastapi_web.git
```
3. Make copies of the directory renaming them to dev, staging and prod respectively.
```sh
cp -r /path/to/your/application/yourrepository/* /path/to/your/application/dev/
cp -r /path/to/your/application/yourrepository/* /path/to/your/application/staging/
cp -r /path/to/your/application/yourrepository/* /path/to/your/application/prod/
```
You alternatively, within the location of application directory, first, rename the directory `hng_boilerplate_python_fastapi_web` to a manageable name.

```sh
mv hng_boilerplate_python_fastapi_web source_code
```

```sh
cp -r source_code source_dev_code
cp -r source_code source_staging_code
cp -r source_code source_prod_code
```
These application directories represent the dev, staging and prod environments repectively.

