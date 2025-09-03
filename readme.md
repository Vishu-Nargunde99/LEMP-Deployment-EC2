# Deploy Dynamic Website using LEMP
## Introduction 
Hello everyone ,
here we can learning the how to deploy static website through LAMP tactic. first of all we understand the what is LAMP      

 L (🐧 Amazon Linux) - In LEMP "L" is stand for Linux, which  means we are using Amazone Linux OS for our virtual machine . Amazon Linux is a Linux-based operating system provided and maintained by AWS. It is optimized for performance on AWS infrastructure and comes with long-term support and security updates. It is commonly used for deploying applications on EC2 instances.   
       
 E [Nginx](w) - In LEMP "E" stands for Nginx. Nginx is a high-performance web server used for serving static content, load balancing, and acting as a reverse proxy. It is known for its speed, scalability, and low resource usage. In the LEMP stack, Nginx replaces Apache.

 M (🐬 MariaDB)  - In the LEMP "M" stand for MariaDB, Which means we are creating our own database. MariaDB is an open-source relational database management system (RDBMS) that is a drop-in replacement for MySQL. It is fast, scalable, and secure, making it a popular choice for web and enterprise applications.

 P (🐘 PHP) - In LEMP "P" stand for PHP.  We are using php PHP (Hypertext Preprocessor) is a widely-used open-source server-side scripting language. It is especially suited for web development and can be embedded into HTML. PHP works seamlessly with Apache and MariaDB to build dynamic websites and applications.

 ## 🚀 Prerequisites

- AWS account
- Basic knowledge of Linux commands
- Static website files (HTML, php)

## 🛠️ Setup Instructions

### 1. Create Security Group
- Name - LEMP-SG
- Discription - Allow HTTP&Https, SSH, Mysql/Aurora
- Inbound Rule -
    1. type - SSh, Source - Anywhere-IPv4
    2. type - HTTP, Source - Anywhere-IPv4
    3. type - HTTPS, Source - Anywhere-IPv4
    4. Type - Mysql/Aurora, Source - Anywhere-IPv4
- create Security group

![alt text](Images/LEMP-SG.PNG)

### 2. Launch EC2 Instance

- Select **Amazone Linux** as the AMI
- Choose a t2.micro instance (Free Tier)
- Create/choose a key pair
- Security Group - LEMP-SG
- Launch instance

![alt text](Images/instance.PNG)

### 3. Connect to EC2 via SSH
```
 ssh -i "california-key.pem" ec2-user@ec2-3-101-152-71.us-west-1.compute.amazonaws.com 
 ```
 ![alt text](<Images/git bash.PNG>)

### 4. Install Nginx 
```
sudo yum update -y 
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```
### 5. Install MariaDB
```
sudo yum install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb
```
### 6. Install PHP
```
sudo yum install php -y
sudo systemctl start php-fpm
sudo systemctl start php-fpm
```
### 7. Go To default Directory of Apache
```
cd /usr/share/nginx/html
```
![alt text](<Images/default path.PNG>)

### 8. Create HTML file 
```
sudo vim signup.html
``` 
![alt text](<images/signup cmd.PNG>)

### Below copy-paste in signup.html file 

``` 
<!DOCTYPE html>
<html>
<head>
<title>Signup Form</title>
</head>
<body>
<h2>Signup Form</h2>
<form action="submit.php" method="post">
<label for="name">Name:</label><br>
<input type="text" id="name" name="name" required><br><br>
 
        <label for="email">Email:</label><br>
<input type="email" id="email" name="email" required><br><br>
 
        <label for="website">Website:</label><br>
<input type="url" id="website" name="website"><br><br>
 
        <label for="comment">Comment:</label><br>
<textarea id="comment" name="comment" rows="4" cols="50"></textarea><br><br>
 
        <label>Gender:</label><br>
<input type="radio" id="female" name="gender" value="female" required>
<label for="female">Female</label><br>
 
        <input type="radio" id="male" name="gender" value="male">
<label for="male">Male</label><br>
 
        <input type="radio" id="other" name="gender" value="other">
<label for="other">Other</label><br><br>
 
        <input type="submit" value="Submit">
</form>
</body>
</html>
``` 
### 9. Create submit.php file 
```
sudo vim submit.php 
```
![alt text](<images/submit code cmd.PNG>)

### Below copy-paste in submit.php file 

```
<?php
error_reporting(E_ALL);
ini_set('display_errors', 1);
 
$name = $_POST['name'];
$email = $_POST['email'];
$website = $_POST['website'];
$comment = $_POST['comment'];
$gender = $_POST['gender'];
 
// Database connection
$servername = "localhost";
$username = "root";
$password = "root";
$dbname = "facebook";
 
// Create connection
$conn = mysqli_connect($servername, $username, $password, $dbname);
 
// Check connection
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
 
// Insert query
$sql = "INSERT INTO user (name, email, website, comment, gender)
        VALUES ('$name', '$email', '$website', '$comment', '$gender')";
?>
 
<!DOCTYPE html>
<html>
<head>
<title>Form Submission Result</title>
</head>
<body>
<?php
    if (mysqli_query($conn, $sql)) {
        echo "<h2>✅ New record created successfully!</h2>";
        echo "<h3>Submitted Information:</h3>";
        echo "<ul>";
        echo "<li><strong>Name:</strong> " . htmlspecialchars($name) . "</li>";
        echo "<li><strong>Email:</strong> " . htmlspecialchars($email) . "</li>";
        echo "<li><strong>Website:</strong> " . htmlspecialchars($website) . "</li>";
        echo "<li><strong>Comment:</strong> " . htmlspecialchars($comment) . "</li>";
        echo "<li><strong>Gender:</strong> " . htmlspecialchars($gender) . "</li>";
        echo "</ul>";
    } else {
        echo "<h3>❌ Error: " . $sql . "<br>" . mysqli_error($conn) . "</h3>";
    }
 
    mysqli_close($conn);
    ?>
</body>
</html>
```
### 10. Create a database for Application
```
sudo mysql
```
![alt text](<images/sudo mysql.PNG>)

### 11. Set the password for user in Database
```
alter user root@localhost identified by "root";
```
![alt text](<images/alter user.PNG>)

#### Then enter exit 

### 12. Login to Database using password 
```
sudo mysql -u root -p 
```
![alt text](<images/login database.PNG>)

Then You can enter password above **"root"**

### 13. create database
```
create database facebook;
```
![alt text](<images/create database.PNG>)

### 14. Use database
```
use facebook;
```
![alt text](<images/use database.PNG>)

### 15. create table in database facebook.
```
create table user(name varchar(20), email varchar(100), website varchar(255), comment varchar(200), gender varchar(10));
```
![alt text](<images/create table.PNG>)

### Enter exit.

### 16. install connector for php to mysql.
```
sudo yum install php8.4-mysqlnd.x86_64 -y
```
![alt text](images/connetor.PNG)

### 17. Restart The packages
```
sudo systemctl restart nginx, mriadb, php-fpm 
```
### 18. Hit the public Ip of server 
```
<public-ip>/signup.html
```
This is my public-ip for your reference. You can run your public p like this
```
3.101.152.71/signup.html
```
![alt text](images/hit-IP.PNG)


### 19. Enter the details of RegistrationForm
 - Name - your name
 - gmail - your sample gmail
 - website - Any website link
 - comment - Enter any comment
 - Gender - Select gender
 - click on submit
 
 ![alt text](<images/signup op.PNG>)

### 20. Output 

![alt text](<images/submit op.PNG>)

## 📘 Overview

This project provides a step-by-step guide to deploying a **dynamic website** using the **LEMP stack (Linux, Nginx, MariaDB, PHP)** on an **Amazon EC2** instance.

The LAMP stack is a popular open-source solution stack used to build and host dynamic web applications. It includes:

- **Amazon Linux** as the operating system,
- **Nginx** as the web server,
- **MariaDB** as the relational database,
- **PHP** as the server-side scripting language.

By combining these technologies, you can create a robust environment capable of running websites that interact with users and databases in real time—such as login systems, contact forms, blogs, and content management systems.

This guide is intended for beginners and intermediate users who want to understand the full deployment lifecycle—from provisioning the server to hosting a live dynamic website on AWS.
