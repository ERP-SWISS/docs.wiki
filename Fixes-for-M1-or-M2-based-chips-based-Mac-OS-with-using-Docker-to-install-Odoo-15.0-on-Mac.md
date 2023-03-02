Installation Odoo 15.0 for Mac OS M1 with Docker

Installing Odoo with Docker helps, when you have M1 or M2 based Mac OS, and some modules don’t work correctly, as example, _webp with Exception ‘cannot import from module _webp’ because of architecture of chip, and you can find error with text 'x86_64', need 'arm64e’.

About the process of installation there are some useful links, which we will attached at the end of this document. We will not describe the whole process of installing Odoo 15.0 with Docker, because it is described in official docs, but there are some nuances and cases, that we would like to describe from our experience. 
  
Step 1 Installing Docker , check version, example:
docker --version
Docker version 20.10.22, build 3a2c30b

Step 2  It is assumed that you have already created a Postgres user. 
<img width="1012" alt="Screen Shot 2023-03-02 at 22 09 48" src="https://user-images.githubusercontent.com/126078189/222524910-2031697c-f6a1-4b06-b5e2-780a6abcd338.png">

￼
Step 3. Working image with Python Python 3.9.2: platform : linux/amd64 is necessary in our case. 
Here's a last example showing you how to
* mount custom addons located in ./addons
* use a custom configuration file located in .config/odoo.conf
Here's a last example showing you how to
* mount custom addons located in ./addons
* use a custom configuration file located in .config/odoo.conf

Docker image in file [docker-compose.txt](https://github.com/ERP-SWISS/docs/files/10874889/docker-compose.txt), just turn it to .yml format and use.

Step 4. — Running Odoo and PostgreSQL with Docker Compose
Clicking run on Docker Desktop or docker-compose up, when you are in your docker project directory

Photo of working docker project in Pycharm
￼
<img width="239" alt="docker-compose yml" src="https://user-images.githubusercontent.com/126078189/222525014-55068c90-ea9e-4ad5-9d47-20cb4bbc5e75.png">

Some useful links:
1. https://www.odoo.com/documentation/15.0/administration/install/install.html
2. https://hub.docker.com/_/odoo/
3. If architecture of your chip differs from this, find your version image in https://hub.docker.com/r/amd64/odoo/ 
￼
<img width="463" alt="Supported architectures (more info)" src="https://user-images.githubusercontent.com/126078189/222525049-875f7293-d99b-455b-9613-00decccf0714.png">

