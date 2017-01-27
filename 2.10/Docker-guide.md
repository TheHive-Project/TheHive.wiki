# Install TheHive using docker

This guide assume that you will use docker.


## How to use docker image

### Easiest way to start TheHive:
```
docker run certbdf/thehive
```

### Exposing the port
TheHive listens on 9000/tcp. In order to make the port accessible add --publish parameter:
```
docker run --publish 8080:9000 certbdf/thehive
```
Then you can hit http://localhost:8080 or http://host-ip:8080 in your browser.

### Specify persistent data location
TheHive stores its data in /data (inside the container). You can add --volume parameter :
```
docker run --volume /path/to/persistent/data:/data certbdf/thehive
```

### Custom configuration
**TODO** Est-ce qu'il faut garder des fichiers séparés ? Si on remplace thehive.conf sans include misp.conf on n'aura pas la conf misp. Ca risque de rendre l'ensemble moins clair.


Default configuration is enough to start TheHive and Cortex but most most analyzers require configuration. Configuration is splitted in the following files:
 * `/opt/docker/thehive.conf` main configuration file for TheHive. By default, it includes `misp.conf`
 * `/opt/docker/misp.conf` configuration to permit TheHive to connect to a MISP server
 * `/opt/docker/cortex.conf` main configuration file for Cortex. By default it includes `analyzers.conf`
 * `/opt/docker/analyzers/conf` configuration for analyzers.

If you wish to adapt the default configuration, add a volume parameter to overwrite the configuration file:
```
docker run --volume /path/to/your/thehive.conf:/opt/docker/conf/thehive.conf certbdf/thehive
```

You can find configuration details in the [documentation](Configuration.md)

### Environment variables
This image comes with ElasticSearch and Cortex. You can disable them by adding environment one or more following variables:
 * `DISABLE_ELASTICSEARCH`
 * `DISABLE_CORTEX`

```
docker run --env DISABLE_CORTEX --env DISABLE_ELASTICSEARCH certbdf/thehive
```
Disabling ElasticSearch permits to connect to an external ElasticSearch instance. TheHive doesn't work without ElasticSearch.

The server key (`play.crypto.secret` configuration item) is used to secure session data (more details in [playframework documentation](https://www.playframework.com/documentation/2.5.x/ApplicationSecret)). If TheHive runs in cluster mode, all instance must share the same key. Docker generate a random key at startup. If you want to use your own key, you can set the variable `CRYPTO_SECRET`

```
docker run --env DISABLE_CORTEX --env CRYPTO_SECRET=JXGzd9Cyvaaupa4MqMg4fBBvRO7OegikeP7l09HDwkTEJs9vr6KNqSkzglE5wxGX certbdf/thehive
```
