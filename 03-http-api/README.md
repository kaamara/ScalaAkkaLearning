# 03-http-api

REST API licznika (Akka HTTP, typowany aktor) z sondami, metrykami dla Prometheusa i czystym zamykaniem po SIGTERM.

- `GET /counter`, `POST /counter/increment|decrement|reset`
- `GET /health`, `GET /ready` (503 podczas zamykania), `GET /metrics`

```
docker compose up -d --build --wait
curl -X POST localhost:8080/counter/increment
docker compose down
```

Testy: `sbt test`.

## Monitoring

Prometheus (http://localhost:9090) co 15 s pobiera `/metrics` i trzyma historię, Grafana (http://localhost:3000) rysuje z niej wykresy:

```
docker run -d --name grafana --network 03-http-api_default -p 3000:3000 grafana/grafana
```

Źródło danych w Grafanie: `http://prometheus:9090` (nie `localhost`). Przed `docker compose down`: `docker rm -f grafana`.

## Kubernetes

`k8s/` to Deployment (3 repliki, sondy, limity, bez tokena service account) i Service. Działa np. na kind:

```
kubectl apply -f k8s/
kubectl port-forward svc/api 8080:8080
```

Licznik żyje w pamięci Poda, więc każda replika ma własny stan.
