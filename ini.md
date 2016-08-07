#### 文件上传

```php.ini
file_uploads = 1  
upload_max_filesize = 10M  
max_file_uploads = 3  
```

[INI](https://en.wikipedia.org/wiki/INI)  

> 如果需要上传非常大的文件，可能还要调整nginx虚拟主机配置中的[client_max_body_size](http://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)


#### 最长执行时间  

```php.ini
max_execution_time = 5  
```

> 在PHP脚本中可以调用[set_time_limit()](http://php.net/manual/zh/function.set-time-limit.php)函数覆盖这个设置

#### 处理回话

> php默认的会话处理程序会拖慢大型应用，
> 因为这个处理程序把会话数据储存在硬盘中，
> 需要创建不必要的文件I/O，浪费时间。
> 我们应该把会话数据保存在内存中，例如可以使用[Memcached](http://memcached.org)或[Redis](http://redis.io)

```php.ini
session.save_handler = 'memcached'  
session.save_path = '127.0.0.2:111211'  
```

#### 缓冲输出

> 如果在较少的块中发送更多的数据，
> 而不是在较多的块中发送较少的数据，那么网络的效率会更高。
> 也就是说，在较少的片段中把内容传递给访问者的浏览器，
> 能较少HTTp请求总数

```php.ini
output_buffering = 4096  
implicit_flush = false  
```

> 如果想修改输出缓冲区的大小，
> 确保使用的值是4(32位系统)
> 或者8(64位系统)的倍数

#### 真实路径缓存  

> 如果运行的是大型PHP文件（例如 Drupal和Composer组件等），
> 使用了大量文件，增加PHP真实路径缓存的大小能够得到更好的性能
> 真实路径缓存的默认大小为16K
> 这个缓存所需的准确大小不容易确定，不过可以使用一个小技巧。
> 首先，增加真实路径缓存的大小，设为特别大的值，例如256k。
> 然后在一个PHP脚本的末尾加上print_r(realpath_cache_size());
> 输出真实路径缓存的真正大小。
> 最后，把真实路径缓存的大小改为这个真正的值。

```php.ini
relpath_cache_size = 64k
```



