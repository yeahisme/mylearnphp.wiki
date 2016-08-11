#### [func_get_args](http://php.net/manual/zh/function.func-get-args.php)  
返回一个包含函数参数列表的数组

```php
function foo()
{
    $numargs = func_num_args();
    echo "Number of arguments: $numargs<br />\n";
    if ($numargs >= 2) {
        echo "Second argument is: " . func_get_arg(1) . "<br />\n";
    }
    $arg_list = func_get_args();
    for ($i = 0; $i < $numargs; $i++) {
        echo "Argument $i is: " . $arg_list[$i] . "<br />\n";
    }
}

foo(1, 2, 3);
```

#### [is_callable](http://php.net/manual/zh/function.is-callable.php)
is_callable — 检测参数是否为合法的可调用结构

#### [call_user_func](http://php.net/manual/zh/function.call-user-func.php)
call_user_func — 把第一个参数作为回调函数调用

```php
class myclass {
    static function say_hello($a)
    {
        echo "Hello!\n{$a}";
    }
}

$classname = "myclass";

call_user_func(array($classname, 'say_hello'),"xiaoming");
```

#### [call_user_func_array](http://php.net/manual/zh/function.call-user-func-array.php)
call_user_func_array — 调用回调函数，并把一个数组参数作为回调函数的参数

#### [create_function](http://php.net/manual/zh/function.create-function.php)
create_function — Create an anonymous (lambda-style) function

