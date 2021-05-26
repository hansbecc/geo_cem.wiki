## Contribuições para o desenvolvimento do GEOCEM
### Start Docker
```bash
$ sudo systemctl start docker
```
### Start Docker compose
```bash
$ docker-compose -f docker-compose.yml up -d
```

### Enter to the bash of the container
```bash
$ docker exec -it django4geonode /bin/bash
```
### Once logged in the GeoNode image, follow the logs by executing
```
$ tail -F -n 300 /var/log/geonode.log
```
### Stop the container
```
$ docker-compose stop
```
### To see the IPAdress of the container with ID_X
```bash
$ docker inspect ID_X | grep IPAddress.
$ telnet ip_x port_x
```
### Remove container
```bash
$ docker rm ID_container
```
### With recent versions of Docker you can see the space used with:
```bash
$ docker system df
# and prune it with:
$ docker system prune
```

The above command combines the prune command that exists for volumes, containers, networks and images:
```bash
$ docker volume prune

$ docker container prune

$ docker image prune

$ docker network prune
```
All of these have a --help option.