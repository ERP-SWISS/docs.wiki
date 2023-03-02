Installation Odoo 15.0 for Mac OS M1 with Docker

Installing Odoo with Docker helps, when you have M1 or M2 based Mac OS, and some modules don’t work correctly, as example, _webp with Exception ‘cannot import from module _webp’ because of architecture of chip, and you can find error with text 'x86_64', need 'arm64e’.

About the process of installation there are some useful links, which we will attached at the end of this document. We will not describe the whole process of installing Odoo 15.0 with Docker, because it is described in official docs, but there are some nuances and cases, that we would like to describe from our experience. 
  
Step 1 Installing Docker , check version, example:
docker --version

Docker version 20.10.22, build 3a2c30b

Step 2  It is assumed that you have already created a Postgres user. 
<img width="1012" alt="Screen Shot 2023-03-02 at 22 09 48" src="https://user-images.githubusercontent.com/126078189/222518900-2d8a553e-4419-4ff3-82a6-8ecd405edc40.png">
￼
Step 3. Working image with Python Python 3.9.2: platform : linux/amd64 is necessary in our case. 
Here's a last example showing you how to
* mount custom addons located in ./addons
* use a custom configuration file located in .config/odoo.conf
Here's a last example showing you how to
* mount custom addons located in ./addons
* use a custom configuration file located in .config/odoo.conf


version: "3.7"
services:
    odoo:
        image: odoo:15.0
        platform: linux/amd64
        container_name: odoo15
        depends_on:
            - postgresql
        tty: true
        stdin_open: true
        ports:
            - “your port:your port“ # it may be ’8069:8069’
        volumes:
            - ./addons:/mnt/extra-addons
            - ./conf:/etc/odoo
        environment:
            - HOST=postgres12
    postgresql:
        image: postgres:12.4
        container_name: postgres12
        environment:
            - POSTGRES_DB={YOUR DB NAME}
            - POSTGRES_PASSWORD={YOUR PASSWORD}
            - POSTGRES_USER={YOUR USER}
      #- PG_DATA=/var/lib/postgresql/data/pgdata

volumes:
 odoo-web-data:
 odoo-db-data:

Step 4. — Running Odoo and PostgreSQL with Docker Compose
Clicking run on Docker Desktop or docker-compose up, when you are in your docker project directory

Photo of working docker project in Pycharm
<img width="239" alt="docker-compose yml" src="https://user-images.githubusercontent.com/126078189/222518973-1e82ab91-1b1d-44a1-95c2-84f64191db20.png">

￼
Some useful links:
1. https://www.odoo.com/documentation/15.0/administration/install/install.html
2. https://hub.docker.com/_/odoo/
3. If architecture of your chip differs from this, find your version image in https://hub.docker.com/r/amd64/odoo/ 
￼
<img width="463" alt="Supported architectures (more info)" src="https://user-images.githubusercontent.com/126078189/222519002-21444d65-082d-4e6c-9400-de275908e990.png">
