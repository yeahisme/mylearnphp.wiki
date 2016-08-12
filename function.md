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

#### [array_map](http://php.net/manual/zh/function.array-map.php)
将回调函数作用到给定数组的单元上
```php
function cube($n)
{
    return($n * $n * $n);
}

$a = array(1, 2, 3, 4, 5);
$b = array_map("cube", $a);
print_r($b);

function show_Spanish($n, $m)
{
    return("The number $n is called $m in Spanish");
}

function map_Spanish($n, $m)
{
    return(array($n => $m));
}

$a = array(1, 2, 3, 4, 5);
$b = array("uno", "dos", "tres", "cuatro", "cinco");

$c = array_map("show_Spanish", $a, $b);
print_r($c);

$d = array_map("map_Spanish", $a , $b);
print_r($d);
```

#### 回调、匿名函数和闭包
```php
class Product{
    public $name;
    public $price;
    function __construct( $name, $price )
    {
        $this->name = $name;
        $this->price = $price;
    }
}

class ProcessSale{
    private $callbacks;

    function registerCallback( $callback ){
        if( ! is_callable($callback) ){
            throw new Exception( "callback not callable" );
        }
        $this->callbacks[] = $callback;
    }

    function sale( $product ){
        print "{$product->name}: processing \n";
        foreach ( $this->callbacks as $callback ){
            call_user_func( $callback, $product );
        }
    }
}

//[例1]
/*$logger = function ($product){
    print "  logging({$product->name}, {$product->price})\n";
};
$processor = new ProcessSale();
$processor->registerCallback( $logger );
$processor->sale( new Product( "shoes", 6 ) );
$processor->sale( new Product( "coffee", 6 ) );*/

//[例2]
/*class Mailer{
    function doMail( $product ){
        print "  logging({$product->name}, {$product->price})\n";
    }
}

$processor = new ProcessSale();
$processor->registerCallback( array( new Mailer(), "doMail" ) );

$processor->sale( new Product( "shoes", 6 ) );
$processor->sale( new Product( "coffee", 6 ));*/

//[例3]
class Totalizer{
    static function warnAmount( $amt ){
        $count = 0;
        return function ( $product ) use ( $amt, &$count){
            $count++;
            print " count: $count\n";
            if( $count > $amt ){
                print " count outran (max: {$amt})";
            }
        };
    }
}
$processor = new ProcessSale();
$processor->registerCallback( Totalizer::warnAmount(4) );

$processor->sale( new Product( "shoes", 6 ) );
$processor->sale( new Product( "coffee", 6 ));
$processor->sale( new Product( "hat", 6 ));
$processor->sale( new Product( "pants", 6 ));
$processor->sale( new Product( "keyboard", 6 ));
```

