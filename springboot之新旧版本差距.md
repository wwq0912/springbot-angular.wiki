1.x
* servlet


2.x
* servlet
* webflux

所以配置文件的key如果在1.x中需要在中间加.servelt.
Eg:   
server.contextPath=/api  (1.x)         
server.servlet.contextPath=/api (2.x)                   
