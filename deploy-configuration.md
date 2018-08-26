# Deployment 

## Configuration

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

3. Edit traefik configuration

- Part `[api.auth.basic]`

    ```bash
    vim traefik.toml
    ```
    Replace `ocyhc:$apr1$yshixKUc$kxbRgn0Q6dZXbxcCXhO6K/` with your credentials. See [Create htpassword](create-htpassword) to create yours.
