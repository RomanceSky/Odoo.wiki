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
```
git clone https://github.com/odoo-china/odoo_training.git
cd odoo_training
docker-compose up -d
在浏览器中访问 http://localhost:8069
```
界面

[docker-compose up -d](https://note.youdao.com/yws/res/31955/WEBRESOURCE8b9caca30ed69213a84c9126da3f8acd)

我的问题
```
因为是ssh连接到远程，所以如何本地访问odoo的地址（未解决）

可能原因是防火墙问题，设置安全组规则后

[odoo](https://note.youdao.com/yws/res/31960/WEBRESOURCEd5ab8cd18c1835ae43005bfbeb37a42b)

设置后出现500-分析应该是数据库错误
系统中存在多个数据库版本

1、docker-compose up -d 无效

我的方法，重装docker

2、yum-config-manager 文件中首行的python要与centos默认的python版本一致（我是设置软连接将python3指向python,而默认的python版本备份为python2，所以文件首行python改为python2）
```
【参考[Docker 安装 Odoo](https://odoo.net.cn/topic/4621/%E4%BD%BF%E7%94%A8docker5%E5%88%86%E9%92%9F%E5%AE%89%E8%A3%85odoo-%E8%A7%86%E9%A2%91)】