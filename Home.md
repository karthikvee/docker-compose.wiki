Welcome to the docker-compose wiki!
# Define the project

## 1. Create an empty project directory.
For example, if you named your directory my_wordpress:

`cd my_wordpress/`

## 2. Create a docker-compose.yml in the project directory "my_wordpress"

## 3. Build the project
Now, run `docker-compose up -d` from your project directory.

### Understanding docker-compose.yml structure
[image](https://ibb.co/c4U3hq)
![docker-compose.yml structure](https://ibb.co/c4U3hq)
# From Wordpress container connect to mysql:

`apt update`

`apt install mysql-client -y`

`mysql -h db -u wordpress -p`

`show databases;`

`use wordpress;`

`show tables;`

`show columns from wp_users;`

`select * from wp_users;`

`exit`

# depends_on key 
which allows you to specify that a service is only deployed after another service, in this case wordpress only deploys after db.

