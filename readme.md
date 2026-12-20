# Quick reference

[![Build status](https://gitlab.rimkus.it/xmpp/movim-docker/badges/main/pipeline.svg?ignore_skipped=true)](https://gitlab.rimkus.it/xmpp/movim-docker/-/pipelines?ref=main)
[![Latest GitLab release](https://gitlab.rimkus.it/xmpp/movim-docker/-/badges/release.svg)](https://gitlab.rimkus.it/xmpp/movim-docker/-/releases)
[![Docker Hub version](https://img.shields.io/docker/v/ravermeister/movim?sort=semver)](https://hub.docker.com/r/ravermeister/movim/tags)

- 	**Where to find the Docker Image**:
	Docker Hub [ravermeister/movim](https://hub.docker.com/r/ravermeister/movim)
-	**Where to get help**:
	the Movim XMPP MUC - movim@conference.movim.eu
-	**Where to file issues**:
	[https://gitlab.rimkus.it/xmpp/movim-docker](https://gitlab.rimkus.it/xmpp/movim-docker/-/issues)

## supported platforms
 - arm64
 - amd64

# What is Movim?
![logo](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5d/Movim_logo.svg/120px-Movim_logo.svg.png)
Movim is a distributed social network built on top of XMPP, a popular open standards communication protocol. Movim is a free and open source software licensed under the AGPL. It can be accessed using existing XMPP clients and Jabber accounts. Learn more at [movim.eu](https://movim.eu/).

[wikipedia.org/wiki/Movim](https://en.wikipedia.org/wiki/Movim)

# How to use this image

Note, this Image does *not* contain a required Database nor an XMPP Server. 
It is Based on Debian Slim and Consists of mainly:
- nginx (for the movim frontend)
- php-fpm (required for movim frontend and daemon)
- required php modules (e.g. imagick, zip)
- a little shell script for starting php-fpm, nginx and the movim daemon.

## Creating an Admin User

After you've successfully logged in to your Movim Pod, run the following Docker Compose exec command:

```shell
docker exec -u www-data movim \
  cd /usr/local/share/movim \
  && php daemon.php setAdmin example@movim.eu
```

If you're using the [Docker Compose](docker-compose.yml):
```shell
docker-compose exec -u www-data movim \
  bash -c 'cd /usr/local/share/movim && php daemon.php setAdmin example@movim.eu'
```

# How to start this image

## Prepare
Before running the Container, you have to specify an Environment file for Docker e.g. `movim.env`.
See the [.env.example](assets/.env.example) from the assets' folder for an example.  
Add your DB Configuration and set the Correct Value for `DAEMON_URL` to point to your 
external URL for movim e.g., https://movim.example.org

## useful folders
the Following Files and Directories could be of interest:

| Path | Descritption |
|------|--------------|
| /etc/php/conf.d | custom movim.ini |
| /etc/php/pool.d | custom movim fpm.conf |
| /usr/local/share/movim/cache | movim internal cache |
| /usr/local/share/movim/public/cache | movim (frontend) cache |
| /usr/local/share/galene | galener folder |
| /var/log/nginx | nginx log |
| /var/log/php8.2-fpm.log | php-fpm log |
| /usr/local/share/movim/log | movim log |

## Run
:information_source: 
if you would like to use [galene](https://github.com/movim/movim/blob/master/doc/GALENER.md) it is [recommended](https://github.com/jech/galene/blob/master/galene-install.md#run-galene-on-the-server) to set `ulimit` to `65536`.  
for `docker run` this would be the parameter: `--ulimit nofile=65536:65536`

run the image as follows (movim will be available on host Machine at port 8080): 
```shell
docker run -d \
	--name movim \
	--restart always \	
	--env MOVIM_MAIN_URL=https://movim.eternal.domaion \
	# if you use galene add this argument \
	--ulimit nofile=65536:65536 \
	-p 8080:80 \
	-p 1194:1194 \
	-p 8443:8443 \
	-v /path/to/.env:/usr/local/share/movim/.env \
	-v /path/to/movim/cache:/usr/local/share/movim/cache \
	-v /path/to/movim/public/cache:/usr/local/share/movim/public/cache \
	-v /path/to/movim/log:/usr/local/share/movim/log \
	ravermeister/movim:latest
```
or have a look at the [Docker Compose](docker-compose.yml) File.