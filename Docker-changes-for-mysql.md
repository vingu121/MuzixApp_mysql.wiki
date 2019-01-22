build image:
sudo docker build -t muzixapp:1.0.1 .

run image :sudo docker run -p 8090:8080 -d muzixapp:1.0.1

sudo docker run --env="MYSQL_ROOT_PASSWORD=password" -v /my/own/datadir:/var/lib/mysql -p 3306:3306 -d mysql:latest

sudo docker exec -it <sql-container name> bash