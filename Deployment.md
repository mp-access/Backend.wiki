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

Add `.env` file with env variables inside cloned `Infrastructure` repo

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