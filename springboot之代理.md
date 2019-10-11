**正向代理**： 服务端不知道真正的请求来自于哪里         
Eg: VPN  
用户访问外网时，先进入VPN的服务器。 VPN向真正的服务器发请求。          

**反向代理**： 用户不知道自己的请求究竟被发送到哪个具体的机器          
Eg: Ngnix         
用户访问了一个公网IP，服务器接收后自己内部转发到不同的机器      



**Ngnix**  
nginx支持配置反向代理，通过反向代理实现网站的负载均衡。

* 如何获取用户的真实IP呢？
一般情况下request.getRemoteAddr()这个就是用户真实的IP。但是如果通过Nginx转发后这个获得的就是Nginx的IP了
Nginx配置：

```
location / {
proxy_pass http://localhost;
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header REMOTE-HOST $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; --如果经过多次转发他就会形成 ip1, ip2,ip3 第一个是真实的IP
}
```

