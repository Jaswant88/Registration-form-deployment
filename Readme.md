# Registration form deployment
This project is a simple Registration Form that allows users to submit their details. It is built using HTML, CSS, JavaScript (or replace with Django/Node.js/PHP if applicable) and can be deployed on any hosting service.
## project objective
* Deploy the application using an aws ec2 instance .

* Data integrate with mysql database .

* Design and deploy a secure and scalable user registration system .

## Prerequisites 
* An aws account .

* Key pair (.pem file) for ec2 login .

* Basic knowledge of aws and linux .

## Step 1 : Launch ec2 instance

1. Log in to the aws management console .

2. Go to ec2 dashboard and click on launch instance .

3. Choose amaazon linux .

![my image](./Images/Screenshot%202025-08-22%20193414.png)

4. Select aan instance type (t2.micro for free tier) .

![my image](./Images/Screenshot%202025-08-22%20193535.png)

5. Configure :

* key pair : create or existing one .

* Security group : Allow ports  http (80)
 

![my image](./Images/Screenshot%202025-08-22%20193641.png)

6. launch an instance .

![my image](./Images/Screenshot%202025-08-22%20193931.png)

## Step 2 : Connect to ec2 instance 

#### bash 
* ssh -i your-key.pem ec2-user@your-ec2-pubic-ip

* Switch to super user

#### bash 
* sudo -i

## Step 3 : Setup lemp environment

* Create lemp.sh script

#### bash 

* vim lemp.sh

![my image](./Images/Screenshot%202025-07-20%20233510.png)

* paste the following code 

<a href="./lemp.sh">lemp.sh</a>

* Make this script executable :

#### bash 
* chmod +x lemp.sh

![my image](./Images/Screenshot%202025-07-20%20235726.png)

* Run this script

#### bash

* sudo ./lemp.sh

* check service status

#### bash 
* systemctl status nginx mariadb php-fpm

## Step 4 : Create the HTML signup form

#### bash

* cd /usr/share/nginx/html/

* vim signup.html

![my image](./Images/Screenshot%202025-07-21%20001957.png)

* paste the following code :

 <a href="./signup.html">signup.html</a>

 * Save and exit the file .

 ## Step 5 : Create the submit.php file

 #### bash 
 * cd /usr/share/nginx/html/

 * vim submit.php

 ![my image](./Images/Screenshot%202025-07-21%20003947.png)

 * paste the following code

 <a href="./submit.php">submit.php</a>

 * Save and exit the file 

 ## Step 6 : Setup database (mysql)

 * login to mysql 

 #### bash

 * mysql -u root -p

 * Set the password :

 #### Sql

 * alter user root@localhost identified by "root" ;

 ## Step 7 : Create new database and user

 #### sql 

 * Create database myntra ;

 * use myntra 

 * Create table user(id int primary key auto_increment , name varchar(20), email varchar(50), website varchar(100), gender varchar(10), comment varchar(100));

![my image](./Images/Screenshot%202025-07-21%20010433.png)

 #### sql 
 * exit ;

 ## Step 8 : Install database connector :

 #### bash 

 * sudo yum install php8.4-myslnd.x86_64

 ![my image](./Images/Screenshot%202025-07-21%20011104.png)

 ## Step 9 : Restart the services

 #### bash 

 * systemctl restart nginx

 * systemctl restart mariadb

 * systemctl restart php-fpm 

 ## Output

 * Open in browser 

 * http://your-ec2-public-ip/signup.html

 ![my image](./Images/Screenshot%202025-08-22%20204440.png)

 ![my image](./Images/Screenshot%202025-08-22%20204503.png)

 


