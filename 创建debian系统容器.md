# 创建docker容器，debian系统：
- centos7
  ```bash
  docker run -d -i -t --name centos7 --restart=always --privileged=true  -p 23:22 centos:7 /usr/sbin/init 
  ```
 -进入创建的centos7系统容器：
  ```bash
  docker exec -it centos7 bash 
  ```
- 安装工具+更新系统
  ```bash
    yum install net-tools 
    yum update
   ```
   ```bash
    yum install -y yum-utils device-mapper-persistent-data lvm2
   ```
   ```bash
    yum install -y initscripts openssh-server openssl openssl-devel
   ```
   - 重启ssh:
   ```bash
   service sshd restart
   ```
   ```bash
   Redirecting to /bin/systemctl restart sshd.service
   ```
# 创建ubuntu:22.04系统容器
   ```bash
   sudo docker run -it --name ubuntu:22.04 --restart=always  -p 23:22 ubuntu:22.04 /bin/bash
   ```
   ```bash
   docker run -d --name ubuntu:22.04 --restart always -p 23:22 52882761a72a /bin/bash
   ```
   ```bash
   docker run -d -i -t --name ubuntu22 --restart always -p 26:22 52882761a72a /bin/bash
   ```
   ```bash
   docker run -itd -p 20022:22 -p 7000-7020:7000-7020 --name ubuntu2204 --restart always ubuntu:22.04 /bin/bash
   ```
   ```bash
   docker run -itd -p 20022:22 --name whopxx ubuntu:22.04
   ```
# ===OK==
   ```bash
   docker run -d -i -t -p 20022:22 -p 7000-7020:7000-7020 --name ubuntu2204 --restart always ubuntu:22.04 /bin/bash
   ```
   ```bash
   docker exec -ti 19df2b5e3ff0 /bin/bash
   ```
 - 更新系统+安装ssh
   ```bash
   apt update && apt upgrade -y && apt install vim && apt install openssh-server
   ```
- 修改root密码：
   ```bash
   passwd root
   ```
  - 重启ssh
   ```bash
   /etc/init.d/ssh restart
   ```
   - passwd  (添加密码)  OK
   ```bash
   apt-get update && apt install vim && apt install tmux && apt install ssh && service ssh status && service ssh restart
   ```
- 安装wget和curl:
   ```bash
   apt install wget && apt install curl
   ```
   ```bash
   service ssh status  #(ssh服务开启状态)
   ```
   ```bash
   service ssh restart #(重启ssh服务)
   ```
  -  ctrl + p   ctrl + q 退出容器

  - lsb_release -a
 ## 挂载目录容器实列：
  ```bash
  docker run -tid --name baota --net=host --privileged=true --shm-size=1g --restart always -v ~/wwwroot:/www/wwwroot pch18/baota
  ```
  ```bash
  docker run -tid --name baota22 --net=host --privileged=true --shm-size=1g --restart always ubuntu
  ```
  ```bash
  docker run -d -i -t --name ubuntu2201 --net=host --privileged=true --shm-size=1g --restart always ubuntu:22.04 /bin/bash
  ```
  ```bash
  docker run -d -i -t --name debian --net=host --privileged=true --shm-size=1g --restart always debian /bin/bash         #ok
  ```
  - 科技Lion工具脚本：
  ```bash
  bash <(curl -sL kejilion.sh)
  ```
  ```bash
  docker exec -it ubuntu2201 /bin/bash
  ```
  ```bash
  apt update -y && apt upgrade -y
  ```
  ```bash
  apt update
  apt install -y openssh-server
  ```
 - 重启ssh
  ```bash
  service ssh start
  ```
 - 查看ssh是否运行：
  ```bash
  ps aux | grep ssh
  ```
 - 查看是否开启root登录：
  ```bash
  cat /etc/ssh/sshd_config
  ```
 - 需要2两项打开：
   - PermitRootLogin yes
   - PasswordAuthentication yes
 - 重启ssh
  ```bash
  service ssh restart
  ```
  - 登录其他主机命令
    - ssh root@<宿主机IP> -p 22
    - docker start ubuntu2201


  ```bash
  docker run -d -i -t --name debian333 --net=host --privileged=true --shm-size=1g --restart always -p 2222:22 debian /bin/bash
  ```
 
## 宝塔面板：
 - 修改hosts文件：
 - 为了防止宝塔面板自动更新到最新版本，需要修改系统的/etc/hosts文件。打开/etc/hosts文件：
 - vi /etc/hosts
 - 在文件末尾添加以下内容，将宝塔面板的更新服务器指向一个无效的地址：
  ```bash
  echo '127.0.0.1 update.bt.cn' >>/etc/hosts
  echo '127.0.0.1 download.bt.cn' >>/etc/hosts 
  ```
  - 保存并退出编辑器。
  - 全部安装完成后，执行以下内容，避免倌方搞小动作: 
  ```bash   
  echo '127.0.0.1 bt.cn' >>/etc/hosts
  echo '127.0.0.1 localhost' >>/etc/hosts
  ```
 ## 宝塔版本官方下载地址：
   ```bash
   http://download.bt.cn/install/update/LinuxPanel-7.9.10.zip
   ```
   ```bash
   http://www.btkaixin.net/install/src/panel6.zip    #8.02
   ```







