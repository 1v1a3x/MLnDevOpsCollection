Installation
```curl -sSL https://dokploy.com/install.sh | sh```

Run with Docker Compose in Local Docker with docker.sock
```docker swarm init```
```docker logs dockploy```
```docker compose up -d```
```docker swarm leave --force```

Access with 
http://localhost:8080/


------
------ Important for any service add labels block example
services:
    n8n:
        image: n8nio/n8n:latest
        restart: unless-stopped
        # === 1. LABELS ДЛЯ TRAEFIK ===
        labels:
            .... #.n8n-app.# тоже должно быть частью строк конфигурации

            - "traefik.http.routers.n8n-app.service=n8n-app" # имя должно содержать совпадение с image:
            - "traefik.http.routers.n8n-app.rule=Host(\"n8n.localhost\")" # соответственно
            - "traefik.http.routers.n8n-app.entrypoints=web" 
            - "traefik.http.services.n8n-app.loadbalancer.server.port=5678" #заменить на порт из исходного файла
            - "traefik.enable=true"
            - "traefik.docker.network=dokploy-network"
            
            ..... #
            

    ------ and the following at the end of the file # Объявление внешней сети
networks:
  dokploy-network:
    external: true




-----------
Get any docker compose file from dockers collections from services like
https://docs.linuxserver.io/
https://awesome-docker-compose.com/
Public boilerplates 
https://github.com/PAPAMICA/docker-compose-collection
https://github.com/ChristianLempa/boilerplates/tree/main/library/compose
Official Images etc.

AdoptAnyDockerComposeToLocal:
https://chat.z.ai/s/fd06aea5-454e-452c-a7dc-c08139aaa500