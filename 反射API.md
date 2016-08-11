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
