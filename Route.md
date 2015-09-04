# Route

## Quick
##### 1. Add route rule
```php
// use config 
return array(
    'routes' => array(
        '/path/' => array(
            'params'   => '$param1/$param2',
            'callback' => 'class::method',
        ),
    ),
);
```
or
```php
use pt\framework\route as route;
route::add('/path/', 'callback', '$param1/$param2');
```
> `callback` can be a method/function or anonymous function.<br />
> `path` is a rule of pathinfo. like '/User/info/' or '/Product/' or '/'.<br />
> `params` will put value into $_GET.<br />
> example: <br />
> 　　rule: '/Test/'; <br />
> 　　params: '$method/id/$id/$page';<br />
> 　　pathinfo: '/Test/abc/id/1/2';<br />
> 　　callback will get 4 args: abc, id, 1, 2.<br />
> 　　$_GET is array('method'=>'abc', 'id'=>1, 'page'=>2);


##### 2. Execute
```php
route::init();
```

##### IMPORTANT
> Nginx server need set PATH_INFO for fastcgi
```config
location ~ \.php
{
    set $path_info "";
    set $real_script_name $fastcgi_script_name;
    if ($uri ~ "^(.+?\.php)(\/.+)$") {
         set $real_script_name $1;
         set $path_info $2;
    }
    fastcgi_param SCRIPT_FILENAME $document_root$real_script_name;
    fastcgi_param SCRIPT_NAME $real_script_name;
    fastcgi_param PATH_INFO $path_info;
}
```
> And check your rewrite option. Like:
```config
rewrite ^/(.*)$ /index.php last;
# not "rewrite ^/(.*)$ /index.php; 
```