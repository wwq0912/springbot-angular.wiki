main.html.vm 是放在 webapps\newton\src\main\resources\templates\main.html.vm
而他需要的js 是在webapps\newton-frontend下 
而且build完之后不是同一个jar包 怎么做到访问的呢


在PE/LOCAL 是通过nginx转发 PRO/Staing/Others 是通过cuda转发的
* user putty
* cd /etc/nginx
* cd /etc/nginx/conf.d/nginx.static.app.conf