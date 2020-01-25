# Requirements

- docker-compose

# Init

Clone the SysmonSearch repository and execute setup script in the docker directory.

```bash
$ cd SysmonSearch/docker
$ sh ./setup.sh
```

# Start Each Containers

You need to build docker containers for the first time.

## elasticsearch

```bash
$ docker-compose up elasticsearch

// Wait a while and check if elasticsearch is ready
$ curl localhost:9200
```

## kibana

```bash
docker-compose up kibana

//First time setup takes long time. if server becomes ready, open localhost:5601 in web browser.
```

## stixioc-import-server

```bash
docker-compose up stixioc-import-server
```

---

# Start All Containers

You can start all containers at once.

```bash
docker-compose up
```
---
