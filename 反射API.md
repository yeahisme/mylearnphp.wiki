[ReflectionClass](http://php.net/manual/zh/class.reflectionclass.php)  
ReflectionClass 类报告了一个类的有关信息。  

[ReflectionMethod](http://php.net/manual/zh/class.reflectionmethod.php)  
ReflectionMethod 类报告了一个方法的有关信息。

[ReflectionParameter](http://php.net/manual/zh/class.reflectionparameter.php)  
ReflectionParameter 取回了函数或方法参数的相关信息。


```php
class A{}
class Myclass extends A{
    const BRAND = "Nokia";
    public $var1; // 此变量没有默认值……
    protected $var2 = "xyz";
    private $var3 = 100;
    static public $var4; // PHP 5

    static function sayHello(){
        return "Hello world";
    }

    function myclass() {
        // change some properties
        $this->var1 = "foo";
        $this->var2 = "bar";
        return true;
    }
}

$my_class = new ReflectionClass( 'Myclass' );
Reflection::export( $my_class );

//结果
Class [ <user> class Myclass extends A ] {
  @@ E:\www\learn\1.php 3-20

  - Constants [1] {
    Constant [ string BRAND ] { Nokia }
  }

  - Static properties [1] {
    Property [ public static $var4 ]
  }

  - Static methods [1] {
    Method [ <user> static public method sayHello ] {
      @@ E:\www\learn\1.php 10 - 12
    }
  }

  - Properties [3] {
    Property [ <default> public $var1 ]
    Property [ <default> protected $var2 ]
    Property [ <default> private $var3 ]
  }

  - Methods [1] {
    Method [ <user, ctor> public method myclass ] {
      @@ E:\www\learn\1.php 14 - 19
    }
  }
}

```

```php
//检查类
class Myclass{
    const BRAND = "Nokia";
    public $var1; // 此变量没有默认值……
    protected $var2 = "xyz";
    private $var3 = 100;
    static public $var4; // PHP 5

    static function sayHello(){
        return "Hello world";
    }

    function myclass() {
        // change some properties
        $this->var1 = "foo";
        $this->var2 = "bar";
        return true;
    }
}

function classData( ReflectionClass $class ){
    $detail = "";
    $name = $class->getName();
    if( $class->isUserDefined() ){
        $detail .= "$name is user defined\n";
    }
    if( $class->isInternal() ){
        $detail .= "$name is built-in\n";
    }
    if( $class->isInterface() ){
        $detail .= "$name is user isInterface\n";
    }
    if( $class->isAbstract() ){
        $detail .= "$name is an abstract class\n";
    }
    if( $class->isFinal() ){
        $detail .= "$name is a final class(\n";
    }
    if( $class->isInstantiable() ){
        $detail .= "$name can be instantiated\n";
    }else{
        $detail .= "$name can not be instantiated\n";
    }
    return $detail;
}

$my_class = new ReflectionClass( 'Myclass' );
print classData($my_class);
```