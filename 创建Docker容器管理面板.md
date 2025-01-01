 # 容器管理面板_Docker版
 ```bash
  docker run -it -d --name dpanel --restart=always \
 -p 8807:8080 -e APP_NAME=dpanel \
 -v /var/run/docker.sock:/var/run/docker.sock \
 -v /var/dpanel:/dpanel dpanel/dpanel:lite 
 ```