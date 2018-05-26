环境:

Centos7(ssh 远程连接 阿里云服务器)

第一步：安装docker

【官网安装】

```
$ sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

$ sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

$ sudo yum-config-manager --enable docker-ce-edge

$ sudo yum-config-manager --enable docker-ce-test

$ sudo systemctl start docker

$ sudo docker run hello-world

```
第二步:下载odoo

git clone https://github.com/odoo-china/odoo_training.git
cd odoo_training
docker-compose up -d
在浏览器中访问 http://localhost:8069

我的问题：
因为是ssh连接到远程，所以如何本地访问odoo的地址（未解决）