+ [iconv_strlen](http://php.net/manual/zh/function.iconv-strlen.php) — 返回字符串的字符数统计
+ [iconv](http://php.net/manual/zh/function.iconv.php) — 字符串按要求的字符编码来转换
```php
if ($handle = opendir('../zdh')) {
    echo "Directory handle: $handle\n";
    echo "Files:\n";

    /* 这是正确地遍历目录方法 */
    while (false !== ($file = readdir($handle))) {
		echo mb_detect_encoding($file);	
        echo iconv('GB2312','UTF-8', $file) . "\n";
    }

    closedir($handle);
}
```

```php
在PHP使用UTF-8字符编码，php.ini文件中设置最简单
default_charset = "UTF-8";
很多PHP函数都会使用这个默认的字符集，例如htmlentities()、html_entity_decode()、htmlspecialchars(),
以及mbstring拓展提供的函数。如果没像下面这样使用header()函数明确指定字符集，
在PHP返回的响应中，Content-Type首部默认也是用这个默认值。
header('Content-Type: applicaiton/json;charset=utf-8');
```

+ [mb_strlen](http://php.net/manual/zh/function.mb-strlen.php) — 
+ [mb_detect_encoding](http://php.net/manual/zh/function.mb-detect-encoding.php) — 
+ [mb_convert_encoding](http://php.net/manual/zh/function.mb-convert-encoding.php) — 
+ []() — 