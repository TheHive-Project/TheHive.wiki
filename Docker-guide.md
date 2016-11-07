# Install TheHive using docker

This guide assume that you will use docker.


## 1. Prepare the system

```
mkdir -p /opt/thehive/etc /opt/thehive/data
```

## 3. Install and run ElasticSearch

The database used by TheHive is ElasticSearch. You can also use it with docker as [described in the installation guide](Installation-guide#34-Elasticsearch-inside-a-docker).

Note that you have to specify a path for persistent data. Let's assume that it's `/opt/thehive/data` for this guide.

## 2. Install and run TheHive


```
docker --rm \
  --publish 127.0.0.1:9000:9000
  --volume /opt/thehive/data:/data \
  certbdf/thehive:latest
```
If you wish to adapt the default configuration, add a `volume` parameter to overwrite the configuration file:
```
--volume /path/to/your/application.conf:/opt/docker/conf/application.conf
```

## 3. First start

- Open your browser and connect to http://ADDRESS_OF_YOUR_SERVER:9000.
- Follow [4.3. First start in the Installation guide](Installation-guide#43-first-start) to start using TheHive.
