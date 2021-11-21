## Frps服务端docker安装
Frp 是一个高性能的反向代理应用，可以帮助您轻松地进行内网穿透，对外网提供服务，支持 tcp, http, https 等协议类型，并且 web 服务支持根据域名进行路由转发。
* Install（安装）

`docker image pull cloverzrg/frps-docker`

新建配置目录
```
mkdir -p /home/docker/frps/conf
cd /home/docker/frps/conf/
```
* 编辑配置
`vi frps.ini`
```
[common]
bind_port = 7700
token = 10RkxcqbIO23232
vhost_http_port = 80
vhost_https_port = 443

dashboard_port = 7500
dashboard_user = admin
dashboard_pwd = 10RkxcqbIO8Duydg

tcp_mux = true
max_pool_count = 10
subdomain_host = 
```




