Welcome to the docker-compose wiki!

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

