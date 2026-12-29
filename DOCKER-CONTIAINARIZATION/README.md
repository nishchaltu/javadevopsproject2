# Docker Containerization Assignment

## Objective
Learn Docker basics and deploy a web server inside a Docker container.

## Tools Used
- Docker Desktop
- Docker Engine
- Nginx
- Windows PowerShell

## Practical Steps

### 1. Check Docker Version
```powershell
docker --version
```

### 2. Download Nginx Image
```powershell
docker pull nginx
```

### 3. Run Nginx Container
```powershell
docker run -d -p 8080:80 --name my-web-server nginx
```

### 4. Check Running Containers
```powershell
docker ps
```

### 5. Access Web Server
Open http://localhost:8080 in the browser.

### 6. Manage Containers
```powershell
docker stop my-web-server
docker start my-web-server
docker restart my-web-server
```

### 7. Monitor Containers
```powershell
docker stats my-web-server
docker logs my-web-server
docker inspect my-web-server
```

## Result
Successfully deployed an Nginx web server inside a Docker container and learned basic Docker container management and monitoring.

## Conclusion
Docker helps developers package, deploy, manage and run applications consistently using containers.