Run 
```
docker compose up -d
docker compose ps
```

Test
```
docker exec -it app_container sh
ping db
nc -zv db 5432
```