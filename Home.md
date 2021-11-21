## Frps服务端docker安装
Frp 是一个高性能的反向代理应用，可以帮助您轻松地进行内网穿透，对外网提供服务，支持 tcp, http, https 等协议类型，并且 web 服务支持根据域名进行路由转发。
* Install（安装）

`docker image pull cloverzrg/frps-docker`

* 新建配置目录

`mkdir -p /home/docker/frps/conf  
cd /home/docker/frps/conf/
vi frps.ini
```````

