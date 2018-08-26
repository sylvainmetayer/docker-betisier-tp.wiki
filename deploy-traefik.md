# Deploy it with traefik binary

## [Configuration](deploy-configuration)

## Run it with a traefik binary

- Grab the latest release for your system at [Traefik repository](https://github.com/containous/traefik/releases/latest)

- Move it to `/usr/bin` and make it executable

    ```bash
    sudo mv traefik /usr/bin/traefik
    sudo chmod +x /usr/bin/traefik
    ```

- Copy configuration file to `/etc`

    ```bash
    sudo cp traefik.toml /etc/traefik.toml
    ```
- Allow traefik to access ports <1024

    ```bash
    sudo apt install libcap2-bin
    sudo setcap 'cap_net_bind_service=+ep' $(which traefik)
    ```
- Copy service file in `/etc/systemd/system`

    ```bash
    sudo cp conf/traefik.service /etc/systemd/system/traefik.service
    ```
- Start traefik

    ```bash
    sudo systemctl start traefik
    ```
- Check traefik is alive

    ```bash
    curl http://localhost:8082/ping
    sudo netstat -nlpt
    ```
    It should return `OK` for the first command and you should see traefik listening on 3 port with the second one.

- Start container

    ```bash
    docker network create traefik && \
    docker-compose up -d
    ```

- The site will be available at [http://test.sylvainmetayer.fr](http://test.sylvainmetayer.fr)
- Go to [http://127.0.0.1:8083](http://127.0.0.1:8083) with credentials that you have defined (see below) to see admin panel
- Go to [http://127.0.0.1:8082/ping](http://127.0.0.1:8082/ping) to see if traefik is alive
- You can check with `docker ps` the state of your containers