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

```bash
vim traefik.toml
```

- Part `[frontends.admin] -> basicAuth` :Replace `ocyhc:$apr1$yshixKUc$kxbRgn0Q6dZXbxcCXhO6K/` with your credentials. See [Create htpassword](create-htpassword) to create yours.
- Part `[acme] -> email` : replace `YOU@EMAIL.COM` with your email (required by letsencrypt)
- Part `[frontends.admin.routes.route01] -> rule` : Replace `ADMIN.YOUR_DOMAIN.FR` with your admin domain so you can access admin panel.
