# Deploy it with Docker

## [Configuration](deploy-configuration)

## Run it with a Full Docker architecture

```bash
docker network create traefik && \
docker-compose up -d && \
docker-compose -f traefik.yml up -d
```

- The site will be available at [http://test.sylvainmetayer.fr](http://test.sylvainmetayer.fr)
- Go to [http://127.0.0.1:8083](http://127.0.0.1:8083) with credentials that you have defined to see admin panel
- Go to [http://127.0.0.1:8082/ping](http://127.0.0.1:8082/ping) to see if traefik is alive
- You can check with `docker ps` the state of your containers

> Warning : You may need to run traefik container as root (`sudo docker-compose -f traefik.yml up -d`) so traefik can access ports below 1024
