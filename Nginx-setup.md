
install apache docker container

docker run -it -d --name apache1 ubuntu:latest

docker commit -m "appache server" apache1 apache:latest 

echo "" > /var/www/html/index.html

vim /var/www/html/index.html

docker run -it -d --name ngnix ubuntu:latest

docker exec -it ngnix /bin/bash
https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-load-balancing


