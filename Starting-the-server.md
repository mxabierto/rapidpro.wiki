# How to start:

```
cd docker_postgres 
docker build -t postgres-rp .
cd ..
docker build -t rapidpro .
docker run --name postgres-rp -e TEMBAPASSWD=supersecret -d postgres-rp
docker run --name redis-rp -p 6379:6379 -d redis
docker run --link postgres-rp:postgres --link redis-rp:redis \
 -e SEND_MAIL=True \
 -e DEBUG=False \
 -e EMAIL_HOST_USER=rapidpro@email.com \ 
 -e EMAIL_HOST_PASSWORD=supersecret \
 -e DEFAULT_LANGUAGE=es \
 -e SEND_WEBHOOKS=True \
 -e SECRET_KEY=supersecret \
 -e SEND_MESSAGES=True -p 8000:8000 -p 5555:5555 -d rapidpro
```

In your browser: 
* if using `docker-machine`: `http://192.168.99.100:8000/` 
* if using `docker` directly: `http://localhost:8000/` 