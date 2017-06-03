1.安装
---
1、`phpar`包方式安装
- `phpunit`根据不同`php`版本选择相应的版本  
- 下载`phpar`归档文件包  
- 可以用`windows`批处理，进入`phpunit.phpar`同级目录，建phpunit.bat文件

```
C:\bin> echo @php "%~dp0phpunit.phar" %* > phpunit.cmd
C:\bin> phpunit --version
PHPUnit x.y.z by Sebastian Bergmann and contributors.
```
2、composer 方式安装

2.编码测试
---
1. 依赖关系`@depends`
1. 数据提供器`@dataProvider`
1. 对异常进行测试`@expectException`
1. 对错误进行测试
1. 对输出进行测试

3.基镜
--
1. 在编写测试时，最费时的部分之一是编写代码来将整个场景设置成某个已知的状态，并在测试结束后将其复原到初始状态。这个已知的状态称为测试的 基境(`fixture`)  
1. 测试类的每个测试方法都会运行一次 `setUp()` 和 `tearDown()` 模板方法（同时，每个测试方法都是在一个全新的测试类实例上运行的）  
2. `setUpBeforeClass()`与`tearDownAfterClass()`模板方法将分别在测试用例类的第一个测试运行之前和测试用例类的最后一个测试运行之后调用

```
<?php
use PHPUnit\Framework\TestCase;

class TemplateMethodsTest extends TestCase
{
    public static function setUpBeforeClass()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
    }

    protected function setUp()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
    }

    protected function assertPreConditions()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
    }

    public function testOne()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
        $this->assertTrue(true);
    }

    public function testTwo()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
        $this->assertTrue(false);
    }

    protected function assertPostConditions()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
    }

    protected function tearDown()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
    }

    public static function tearDownAfterClass()
    {
        fwrite(STDOUT, __METHOD__ . "\n");
    }

    protected function onNotSuccessfulTest(Exception $e)
    {
        fwrite(STDOUT, __METHOD__ . "\n");
        throw $e;
    }
}
```
结果如下：

```
phpunit TemplateMethodsTest
PHPUnit 6.1.0 by Sebastian Bergmann and contributors.

TemplateMethodsTest::setUpBeforeClass
TemplateMethodsTest::setUp
TemplateMethodsTest::assertPreConditions
TemplateMethodsTest::testOne
TemplateMethodsTest::assertPostConditions
TemplateMethodsTest::tearDown
.TemplateMethodsTest::setUp
TemplateMethodsTest::assertPreConditions
TemplateMethodsTest::testTwo
TemplateMethodsTest::tearDown
TemplateMethodsTest::onNotSuccessfulTest
FTemplateMethodsTest::tearDownAfterClass


Time: 0 seconds, Memory: 5.25Mb

There was 1 failure:

1) TemplateMethodsTest::testTwo
Failed asserting that <boolean:false> is true.
/home/sb/TemplateMethodsTest.php:30

FAILURES!
Tests: 2, Assertions: 2, Failures: 1.
```
4.命令行`command`
---
`--bootstrap`  
在测试前先运行一个 `"bootstrap" PHP` 文件。

`--configuration, -c`  
从 `XML` 文件中读取配置信息。  
如果`phpunit.xml`或`phpunit.xml.dist`（按此顺序）存在于当前工作目录并且未使用`--configuration`，将自动从此文件中读取配置。  

`--coverage-html`  
生成`HTML`格式的代码覆盖率报告。  
请注意，此功能仅当安装了`tokenizer`和`Xdebug`这两个 `PHP` 扩展后才可用 

`--log-junit`  
为运行的测试生成`JUnit XML`格式的日志文件。  

`--log-tap`  
为运行的测试生成 `Test Anything Protocol (TAP)` 格式的日志文件。 

`--log-json`  
生成 `JSON` 格式的日志文件。  

exmaple:

```
D:\phpStudy\php\php-5.6.27-nts\php.exe C:\bin\phpunit.phar --bootstrap E:\htdocs\Apps\asamu\Application\Home\Testcase\autoload.php --configuration E:\htdocs\Apps\asamu\Application\Home\Testcase\phpunit.xml
```

5.配置文件`config`
---

```
<phpunit bootstrap="autoload.php">
    <testsuites>
        <testsuite name="asamu">
            <!--<file>UserServiceTest.php</file>-->
            <file>IndexControllerTest.php</file>
            <!--<file>CouponControllerTest.php</file>-->
        </testsuite>
    </testsuites>
    <logging>
        <log type="coverage-html" target="./report" lowUpperBound="35" highLowerBound="70"/>
        <!--<log type="coverage-clover" target="/tmp/coverage.xml"/>
        <log type="coverage-php" target="/tmp/coverage.serialized"/>
        <log type="coverage-text" target="php://stdout" showUncoveredFiles="false"/>-->
        <!--<log type="json" target="./export/logfile.json"/>
        <log type="tap" target="./export/logfile.tap"/>-->
        <log type="junit" target="./export/logfile.xml" logIncompleteSkipped="false"/>
        <!--<log type="testdox-html" target="./testdox.html"/>-->
        <log type="testdox-text" target="./export/testdox.txt"/>
    </logging>
    <php>
        <includePath>.</includePath>
        <!--<ini name="foo" value="bar"/>
        <const name="foo" value="bar"/>
        <var name="foo" value="bar"/>
        <env name="foo" value="bar"/>
        <post name="foo" value="bar"/>
        <get name="foo" value="bar"/>
        <cookie name="foo" value="bar"/>
        <server name="foo" value="bar"/>
        <files name="foo" value="bar"/>
        <request name="foo" value="bar"/>-->
        <get name="auth_code" value="tests"/>
    </php>
    <filter>
        <whitelist processUncoveredFilesFromWhitelist="true">
            <directory suffix=".php">./../Service</directory>
            <!--<file>UserService.class</file>-->
            <!--<exclude>-->
                <!--<directory suffix=".php">/path/to/files</directory>-->
                <!--<file>/path/to/file</file>-->
            <!--</exclude>-->
        </whitelist>
    </filter>
</phpunit>
```

6.数据库测试
---

测试替身
---
> 为什么需要`mock`对象呢？有时候，很难测试被测系统（`System Under Test`，“被测系统”以下简称`SUT`），因为`SUT`依赖一些不能在测试环境使用的组件。这些组件有可能不可用（如第三方系统），或者他们不能返回测试中期望的结果，或者是这些组件执行后会带来负面效果（如修改数据库中的数据）。这时候，就需要mock对象来解决这些问题。`Mock`对象提供相同的`API`，供`SUT`调用，使得`SUT`可以正常运转。如果希望在测试中大范围的使用`mock`对象，对程序开发而言也有要求，程序开发过程中必须依照高内聚，底耦合的策略，并且尽量使用接口编程，这样`mock`类才可以去模仿——通过继承和多态，否则`mock`对象没有用武之地。这一点，也暴露出了`mock`类的短板，`mock`只能模拟类中的`public`，`protected`函数，如果是`static`， `private`或`final`函数，`mock`对象无能为力。

代码覆盖率`code coverage`
---
> 计算机科学中所说的代码覆盖率是一种用于衡量特定测试套件对程序源代码测试程度的指标。拥有高代码覆盖率的程序相较于低代码低概率的程序而言测试的更加彻底、包含软件 bug 的可能性更低

断言`assert`
---
`assertArrayHasKey()`  
`assertArrayHasKey(mixed $key, array $array[, string $message = ''])`  
当 `$array` 不包含 `$key` 时报告错误，错误讯息由 `$message` 指定。
`assertArrayNotHasKey()` 是与之相反的断言，接受相同的参数。

`assertContains()`    
`assertContains(mixed $needle, Iterator|array $haystack[, string $message = ''])`  
当 `$needle` 不是 `$haystack` 的元素时报告错误，错误讯息由 `$message` 指定。
`assertNotContains()` 是与之相反的断言，接受相同的参数。  
`assertAttributeContains()` 和 `assertAttributeNotContains()` 是便捷包装(`convenience wrapper`)，以某个类或对象的 `public、protected 或 private` 属性为搜索范围。

注解`annotation`
---
`@test`  
除了用 `test` 作为测试方法名称的前缀外，还可以在方法的文档注释块中用 `@test` 标注来将其标记为测试方法。  
`@covers`  
在测试代码中用 `@covers`标注来指明测试方法想要对哪些方法进行测试,如果提供了此标注，则代码覆盖率信息中只考虑指定的这些方法。   
`@before`   
标注用于指明此方法应当在测试用例类中的每个测试方法开始运行之前调用。    
`@after`   
标注用于指明此方法应当在测试用例类中的每个测试方法运行完成之后调用。 

TDD
---
测试驱动开发，英文全称`Test-Driven Development`，简称`TDD`，是一种不同于传统软件开发流程的新型的开发方法。它要求在编写某个功能的代码之前先编写测试代码，然后只编写使测试通过的功能代码，通过测试来推动整个开发的进行。这有助于编写简洁可用和高质量的代码，并加速开发过程。

