Using docker is the fastest way to deploy Cypress.

1. Ensure the deployment environment, either a Linux VM or your local machine, has docker installed.

2. Copy the [cypress repo](https://github.com/projectcypress/cypress) to a VM or your local machine and ensure you're on branch `cypress_v7`

3. Configure environment variables by updating docker-compose.yml. Update the following variables for your deployment:

- USE_SSL: When set to `true`, this enables the nginx reverse proxy to serve the app behind https. By default, self-signed certs are in the `./docker/nginx/ssl-certs` directory. Replace `cert.txt` and `key.txt` with the appropriate certs for your domain. Set USE_SSL to false to serve the app over http.

- SECRET_KEY_BASE: a SECRET_KEY_BASE is provided as an example. For production deployment, generate new secret key with `openssl rand -hex 64`

4. Spin up app with `docker compose up -d`