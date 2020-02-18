| :information_source: We are still working on this tutorial, it is not 100% finished. |
| --- |

## Installation guide for Debian 9 and 10 ##
 Update Debian:

`sudo apt update`

Install NGINX on your server:

`sudo apt install nginx`

Install MariaDB:

`sudo apt install mariadb-server`

Setup MariaDB:

`sudo mysql_secure_installation`

Config MariaDB:

`sudo mariadb`
## MariaDB database configuration ##
Create user for database 

`CREATE USER 'example_user' IDENTIFIED BY 'password';`

Create database 

`CREATE DATABASE example_database;`

Give permissions to database 

`GRANT ALL ON example_user.* TO 'example_database'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;`

Reload privileges 

`FLUSH PRIVILEGES`

Close MariaDB terminal

`exit;`
## ##
Update and reboot server:

`sudo apt update -y && sudo reboot`

Install screen

We use screen to run multiple windows inside Linux.

`apt install screen`