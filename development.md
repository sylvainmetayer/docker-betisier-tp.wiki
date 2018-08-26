## Development

1. Edit database configuration

    ```bash
    cp db.env.example db.env
    vim  db.env
    ```

2. Edit application configuration according to your database configuration

    ```bash
    cp conf/config.inc.php.example conf/config.inc.php
    vim conf/config.inc.php
    ```

3. Run it

    ```bash
    docker-compose -f dev.yml up -d
    ```

The site is now available at [http://localhost:8080](http://localhost:8080)
