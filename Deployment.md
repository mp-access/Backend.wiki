Check for updates
```
apt update & apt upgrade
```

If got sh instead of bash
```
/bin/bash
```

**Assuming git & docker is installed**

Pull [mp-access/Infrastructure](https://github.com/mp-access/Infrastructure) repo

```
git clone https://github.com/mp-access/Infrastructure.git
```

### Env variables necessary
Add `.env` file with env variables inside cloned `Infrastructure` repo

```
# Default environment variables
# Docker will inject these variables in the docker-compose file.
# These values will be overwritten if shell contains the same variables

# Database credentials
DB_USER=<postgres user>
DB_PASSWORD=<postgres password>

# Identity provider credentials
KEYCLOAK_USER=<keycloak admin user>
KEYCLOAK_PASSWORD=<keycloak admin password>
KEYCLOAK_REALM=access
AUTH_SERVER=https://info1-exercises.ifi.uzh.ch
JWK_URI=http://keycloak:8080/auth/realms/access/protocol/openid-connect/certs

# Mongo DB credentials
MONGO_DB_NAME=<mongodb DB name>
MONGO_DB_USER=<mongodb username>
MONGO_DB_PASSWORD=<mongodb password>

GITHUB_WEBHOOK_SECRET=<secret for github webhooks>
GITLAB_WEBHOOK_SECRET=<secret for gitlab webhooks>

DOCKER_WORKER_HOST=<location of docker worker host>
```

Add `nginx-logs` folder inside `Infrastructure` folder

Add TLS certs for frontend


Add docker certs for mutual auth
Add files under `./docker-certs`
```
ca.pem
cert.pem
key.pem
```

Add `.ssh` folder with ssh keys and config for private repos (see [Private repositories](https://github.com/mp-access/Course-Service/wiki/Setting-up-a-private-repository))
```
mkdir ./.ssh
```


TODO: Replace keycloak-prod.json with correct values for environment

TODO: Configure keycloak for new environment

Start containers
```
docker-compose up -d
```


## Keycloak configuration

1. Create realm, e.g. `dev`. Make sure it is enabled.
2. Clients -> create -> Client ID: `course-service`. Use openid-connect; Access Type `bearer-only`.

![Screenshot 2019-09-12 23 38 49](https://user-images.githubusercontent.com/10435742/64822966-84c86300-d5b6-11e9-9891-90234d72b502.png)


2. Clients -> create -> Client ID: `access-frontend`. Use openid-connect.

![Screenshot 2019-09-12 23 34 39](https://user-images.githubusercontent.com/10435742/64822833-2b603400-d5b6-11e9-9ef8-734c6f81be03.png)


3. Mappers -> create -> `Course service audience`

![Screenshot 2019-09-12 23 40 20](https://user-images.githubusercontent.com/10435742/64823053-b8a38880-d5b6-11e9-9f9f-dbeb1d781503.png)

4. Mappers -> create -> `Groups`

![Screenshot 2019-09-12 23 42 20](https://user-images.githubusercontent.com/10435742/64823156-fd2f2400-d5b6-11e9-83b4-bfd484c183a6.png)