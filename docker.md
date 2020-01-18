# Start with docker


## Requirements

- docker-compose

## Init

Clone the SysmonSearch repository and go to the docker directory.

```bash
cd SysmonSearch/docker
```

## Start Each Containers

You need to build docker containers for the first time.

### elasticsearch

```bash
docker-compose up elasticsearch
curl localhost:9200
```

### kibana

```bash
docker-compose up kibana
```
Open localhost:5601 in web browser.

### stixioc-import-server

```bash
docker-compose up stixioc-import-server
```

---

## Start All Containers

You can start all containers at once.

```bash
docker-compose up
```
---
