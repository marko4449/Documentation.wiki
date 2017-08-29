# Running a container

```````````docker container run -d -p 3306:3306 --name database -e MYSQL_RANDOM_ROOT_PASSWORD=yes mysql```````````

-p publishes a containers ports that the user assigned

-d lets the container run in the background

Random root password is self explanatory. To see the info that was being processed you have to use the logs command.
```````````docker container logs database```````````

If the container is only used for testing and the user wants to automatically remove it after exiting use the --rm option.

Also images have different kinds of versions you can choose for example instead of getting the default ubuntu we add it a colon and the version we need ubuntu:14.04 or centos:7.



## Accessing a running container

Since i have an active SQL container(named database) some time in the future i want to access its bash for whatever reason with the following command.

```````````docker container exec -it database bash```````````

Of course you can create a container and at the same time access it by using this command

```````````docker container run -it --name cent centos:7 bash```````````

exec is to run a command in a running container

-i = interactive t = tty

## Stopping or removing all containers

`docker stop $(docker ps -a -q)`

`docker rm $(docker ps -a -q)`

# Docker network basic commands

## Creating a docker network

```````````docker network create web```````````

Now lets add two existing containers to the newly created network

```````````docker network connect web database```````````

```````````docker network connect web nalpine```````````

# Pinging other containers that are in the same network

Since the newer nginx didnt have a ping command for me to test with the course im learning i was advised to use nginx:alpine image.

`docker container exec nalpine ping database`

`docker container exec nalpine ping mynqinx`

Since mynqinx isnt in the same network the ping command will say that it is a bad address. Then again database is located in the web network just like nalpine that means it will ping the container.

> By testing around a bit i saw that you can add containers to multiple networks and now i can also ping mynqinx which i couldnt before. But further information is needed in case its bad practice having containers in multiple networks.

# Docker Volumes

The best thing about volumes are that multiple containers can use it. Heres an example of a volume in use. Lets say we have a mysql database container with tons of data inside. If the container is removed then the data wont vanish. Meaning you have to remove the volumes individually, which is a great safety precaution.

`docker volume create psqldata`

`docker container run -d --name psql -v psqldata:/var/lib/postgresql/data postgres:9.6.1`

## Updating a database and still using the previous versions data
Previously we ran a container Postgres 9.6.1 with volume psqldata:/var/lib/postgresql/data
`docker container run -d --name psql -v psqldata:/var/lib/postgresql/data postgres:9.6.2`

And thats it the only thing is that only 1 database can be running because only 1 can access it at a time.

# Docker-compose CLI tool installation for linux

First we download it

`sudo curl -o /usr/local/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.15.0/docker-compose-$(uname -s)-$(uname -m)"`

Secondly we give the executable rights 

`sudo chmod +x /usr/local/bin/docker-compose`

And then we check if it has been correctly installed

`docker-compose -v`
## Docker-compose commands
`docker-compose up` same principle as docker container run etc, wont run in background

`docker-compose -d` will run in background

> While fiddling with the docker compose assignment i tried adding phpmyadmin to mysql. To do that just simply add another services with the phpmyadmin image and most importantly add a PMA_ARBITRARY=1 so it can connect to mysql.
