## Generic Setup
```bash
mkdir mongodb_data
```

## Create Environment File
```bash
cp .env.example .env
```

Edit `.env` and set the MongoDB root credentials.

## Create Compose File
```bash
cp docker-compose.sample.yml docker-compose.yml
```

Update `docker-compose.yml` and replace:
- `<account>` with the stack name
- `2701X` with the host port to publish

## Create Proxy Network
```bash
docker network create npm_proxy_<account>_mongodb
```

## Start Stack
```bash
docker compose --env-file .env -f docker-compose.yml up -d
```

## Stop Stack
```bash
docker compose --env-file .env -f docker-compose.yml down
```
