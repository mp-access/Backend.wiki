# Postgres

## To create a backup:
```bash
# ./scripts/backup-postgres.sh <backup filename prefix> <folder where to place backups>

./scripts/backup-postgres.sh dump backups/
```


## To restore:
1. Stop postgres and keycloak
```bash
docker-compose stop keycloak && docker-compose stop postgres
```

2. Remove any db files
```bash
rm -rf volumes/postgres/data/db/*
```

3. Restart postgres

```bash
docker-compose start postgres
```

3. Restore from backup

```bash
# ./scripts/restore-postgres-backups.sh <full or relative path to backup file>

./scripts/restore-postgres-backups.sh backups/dump-2019-09-26_21_22_20.sql
```

4. Restart keycloak
```bash
docker-compose start keycloak
```
