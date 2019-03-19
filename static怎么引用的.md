main.html.vm 是放在 webapps\newton\src\main\resources\templates\main.html.vm<br>
而他需要的js 是在webapps\newton-frontend下 <br>
而且build完之后不是同一个jar包 怎么做到访问的呢


在PE/LOCAL 是通过nginx转发 PRO/Staing/Others 是通过cuda转发的
* user putty
* cd /etc/nginx
* cd /etc/nginx/conf.d/nginx.static.app.conf

在code中nginx.conf.epp
```
        # Newton app static content
        # include conf.d/nginx.static.app.conf;
```
static_content.pp
```
  file_line {'nginx-static-app':
    ensure  => present,
    path    => '/etc/nginx/nginx.conf',
    line    => '        include conf.d/nginx.static.app.conf;',
    match   => '\w*(#)?\w?include conf.d/nginx\.static\.app\.conf;',
    require => [ Package['nginx'], File['/etc/nginx/nginx.conf'] ],
    notify  => Service['nginx'],
  }
```
nginx.static.app.conf
```
root /opt/newton/app-static;
```

所以    <link rel="stylesheet" type="text/css" href="/static/1.0.0-SNAPSHOT/ajs/css/angular-material/angular-material.1.1.0${action.getMinifiedPrefix()}.css"/>
这样/static/1.0.0-SNAPSHOT 会替换掉 去找/opt/newton/app-static下的文件也就是webapps\newton-frontend/src