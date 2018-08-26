# Deploy it with traefik binary

## [Configuration](deploy-configuration)

## Run it with a traefik binary

1. Grab the latest release for your system at [Traefik repository](https://github.com/containous/traefik/releases/latest)

2. Move it to `/usr/bin` and make it executable

    ```bash
    sudo mv traefik /usr/bin/traefik
    sudo chmod +x /usr/bin/traefik
    ```

3. Copy configuration file to `/etc`

    ```bash
    sudo cp traefik.toml /etc/traefik.toml
    ```
4. Allow traefik to access ports <1024

    ```bash
    sudo apt install libcap2-bin
    sudo setcap 'cap_net_bind_service=+ep' $(which traefik)
    ```
5. Copy service file in `/etc/systemd/system`

    ```bash
    sudo cp conf/traefik.service /etc/systemd/system/traefik.service
    ```
6. Start traefik

    ```bash
    sudo systemctl start traefik
    ```
7. Check traefik is alive

    ```bash
    curl http://localhost:8082/ping
    sudo netstat -nlpt
    ```
    It should return `OK` for the first command and you should see traefik listening on 3 port with the second one.

8. Start container

    ```bash
    docker network create traefik && \
    docker-compose up -d
    ```
9. Done :1st_place_medal: !

- The site will be available at [https://test.sylvainmetayer.fr](https://test.sylvainmetayer.fr)
- Go to [https://ADMIN.YOUR_DOMAIN.FR](http://ADMIN.YOUR_DOMAIN.FR) with credentials that you have defined to see admin panel
- in your host, `curl http://127.0.0.1:8082/ping` to see if traefik is alive
- You can check with `docker ps` the state of your containers
