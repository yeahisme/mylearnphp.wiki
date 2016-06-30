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
+ []() — 
+ []() — 
+ []() — 
+ []() — 