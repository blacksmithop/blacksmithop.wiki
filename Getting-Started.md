We will be using Docker to run our project.

First, we'll create a `docker-compose.yml` file

```yml
services:
  # FastAPI service
  fastapi:
    image: blacksmithop/homepage
    container_name: fastapi
    env_file: ".env"
    environment:
      - GITHUB_TOKEN=${GITHUB_TOKEN}
    networks:
      - app_network
    restart: always  # Ensures the container restarts automatically
    expose:
      - "80"  # Expose port 80 for internal communication


  # Nginx service
  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"  # Expose port 80 to the host
    networks:
      - app_network
    restart: always  # Ensures the container restarts automatically
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro  # Mount your custom Nginx config

networks:
  app_network:
    driver: bridge
```

Next, create a `nginx.conf`

```yml
events {}

http {
    # Upstream for FastAPI running on port 80
    upstream fastapi_backend {
        server fastapi:80;
    }

    # Upstream for the Web UI running on port 8080
    upstream webui_backend {
        server ollama-webui:8080;
    }

    # Upstream for the Ollama API running on port 11434
    upstream ollama_backend {
        server ollama:11434;
    }

    # Server block for the main domain (FastAPI)
    server {
        listen 80;
        server_name DOMAIN.com;

        location / {
            proxy_pass http://fastapi_backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```
I like to use a bash script to automate the process
![image](https://github.com/user-attachments/assets/cb586792-d86f-4562-bb90-fb55449b9f99)

`deploy.sh`

```sh
sudo docker compose stop
sudo docker compose rm -f
sudo docker compose pull
sudo docker compose up -d
```