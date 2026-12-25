# Docker practicals

Seven local experiments with Linux containers. Install Docker with Compose v2. Run each recipe from the linked directory and stop each Compose stack with `docker compose down` before starting the next. Use disposable data only: classroom credentials are public and some host ports overlap.

## 1 · [Copy-on-write](cow-demo)
```sh
docker build -t lab-cow .
docker run --rm lab-cow sh -c "echo changed > message.txt; cat message.txt"
docker run --rm lab-cow cat message.txt
```
Only the first container prints the replacement. The image retains the original file.

## 2 · [Runtime configuration](env-demo)
```sh
docker build -t lab-env .
docker run --rm -e APP_ENV=test -e LOG_LEVEL=debug -e DB_URL=demo lab-env
```
Compare with a run without the flags. The app prints runtime values or not-set. Never pass real secrets to this logging example.

## 3 · [Persistent storage](persistent-storage-demo)
```sh
docker build -t lab-data .
docker run --rm -v lab-uploads:/data lab-data
docker run --rm -v lab-uploads:/data lab-data
```
The second run lists both timestamps because the named volume outlives the container.

## 4 · [API gateway](api-gateway-demo)
Run `docker compose up -d --build`. Open http://localhost/users/ and http://localhost/orders/ to compare responses. Nginx strips each prefix and forwards to ports 3001 and 3002 respectively.

## 5 · [Database readiness](dependent-startup-demo/dependent-startup-demo)
Run `docker compose up -d --build`, then `docker compose ps`. MySQL must pass its health check before the backend starts on port 5000. Inspect `docker compose logs backend` if startup stalls.

## 6 · [Mounted secrets](manage-secrets-demo)
Run `docker compose up -d --build`, then `docker compose exec backend sh -c "test -s /run/secrets/db_password && echo mounted"`. Expect mounted without printing the password. The tracked demo file is not confidential. Unlike experiment 5, startup order does not guarantee database readiness.

## 7 · [Scaling](scaling-demo)
Run `docker compose up -d --build --scale backend=3`, then `docker compose ps`. Expect three replicas, each mapping container port 3000 to a different host port. This demonstrates replication, not automatic load balancing.