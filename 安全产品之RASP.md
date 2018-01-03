# 3、安全产品之RASP
## 3.1 什么是RASP？

    RASP 英文为 Runtime application self-protection，它是一种新型应用安全保护技术，
    它将保护程序想疫苗一样注入到应用程序和应用程序融为一体，能实时检测和阻断安全攻击，
    使应用程序具备自我保护能力，当应用程序遇到特定漏洞和攻击时不需要人工干预就可以进行自动重新配置应对新的攻击。
    说白了就是hook某种语言的钩子，实时进行防御，rasp主要是用来防御0day工具，效果超好。

## 3.2 RASP的应用场景？

### 3.2.1 防火墙 vs RASP

RASP 和防火墙一样都能检测流量和内容，也能够终止用户会话。 然而防火墙不拥有应用上下文，不能在应用层检测用户流量，必然安全威胁拦截的准确性肯定没有 RASP 高，误报率也会大大提高。而且在现在移动互联网和云计算盛行的今天，网络边界已经越来越不清晰了，这样也使防火墙的安全防护效果也越来越差。
### 3.2.2 waf vs rasp

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/19.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/19.png

来自openrasp，总结的很详细，笔者没必要，在赘述。请参考https://www.oneasp.com/topic/raspwaf.html

rasp的优点就是能够上下文关联，误报率低，rasp也有很多不足，开发难度大，部署成本高，影响业务性能，笔者真实的业务测试，一般影响7%左右的性能。

## 3.3 RASP架构与实现

### 3.3.1 rasp的形态 

rasp是嵌入到服务器应用程序中的，笔者接触的都是web应用服务器，主流的也就是java、php、python、.net语言开发的。笔者公司主要应用的就是java、php，本书以php举例，java已经有人写了，参考百度的OpenRASP吧，笔者公司应用的与百度还是稍微有区别的。

### 3.3.2 rasp架构

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/18.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/18.png

rasp核心组件分为内核态和应用态：

内核态：主要是hook各种应用服务的底层钩子函数，做关联分析，进行安全防护

应用态：主要是对外的操作接口、配置管理、事件报警

## 3.3 rasp实现
要想开发一套rasp系统，要求很高，必须要了解应用服务器的底层代码以及整个web的执行流程。

笔者拿nginx fastcgi wrapper php架构来说

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/20.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/20.png

这个图来自网上，笔者不过多解释了，在来看看php的架构图

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/21.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/21.png

SAPI:Server Application Programming Interface 服务器端应用编程端口。研究过PHP架构的同学应该知道这个东东的重要性，它提供了一个接口，使得PHP可以和其他应用进行交互数据。 
上述摘自http://www.nowamagic.net/librarys/veda/detail/1285
用户可以详细了解跟zend引擎相关的教程，笔者不再废话。

通过上图知道了php对外的接口是通过sapi，那么php内部是怎么运转的呢？一次请求到结束的生命周期是什么样的呢？

php多线程生命周期

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/22.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/22.png

php多进程生命周期

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/23.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/23.png

上述的生命周期，其实对应的php zend引擎对应的hook阶段，知道这些阶段了，你想做什么事情，易如反掌了吧^_^

php多线程hook

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/24.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/24.png

php多进程hook

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/25.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/25.png

ok，看了上面乱七八糟的图，我想你已经晕头转向了，那下面，我们就来结合代码描述一下吧。

PHP总共有三个模块：内核、Zend引擎、以及扩展层。

  ● PHP内核用来处理请求、文件流、错误处理等相关操作；

  ● Zend引擎（ZE）用以将源文件转换成机器语言，然后在虚拟机上运行它；

  ● 扩展层是一组函数、类库和流，PHP使用它们来执行一些特定的操作。

比如，我们需要mysql扩展来连接MySQL数据库； 当ZE执行程序时可能会需要连接若干扩展，这时ZE将控制权交给扩展，等处理完特定任务后再返还；最后，ZE将程序运行结果返回给PHP内核，它再将结果传送给SAPI层，最终输出到浏览器上。

### 3.3.1 PHP启动第一步

不清楚什么第一第二步是什么？别担心，我们接下来详细讨论一下。让我们先看看第一步，也是最主要的一步。要记住的是，第一步的操作在任何请求到达之前就发生了。

php-fpm启动之后，PHP调用各个扩展的MINIT方法。从而使这些扩展切换到可用状态。看看php.ini文件里打开了哪些扩展吧。 MINIT的意思是“模块初始化”。各个模块都定义了一组函数、类库等用以处理其他请求。

一个典型的MINIT方法如下：

PHP_MINIT_FUNCTION(extension_name){ 
}

这一步，你觉得该干点什么好呢？

当然是加载你自己需要的配置文件，以及hook你需要的钩子函数了。

钩子函数只要hook这几个就好了。

zend_set_user_opcode_handler(ZEND_DO_FCALL, php_XXX_hook_fcall_handler);

zend_set_user_opcode_handler(ZEND_INCLUDE_OR_EVAL,php_XXX_hook_include_or_eval_handler);

zend_set_user_opcode_handler(ZEND_DO_FCALL_BY_NAME,php_XXX_hook_do_fcall_by_name_handler);

### 3.2.2 PHP启动第二步
当一个页面请求发生时，SAPI层将控制权交给PHP层。于是PHP设置了用于回复本次请求所需的环境变量。同时，它还建立一个变量表，用来存放执行过程 中产生的变量名和值。PHP调用各个模块的RINIT方法，即“请求初始化”。一个经典的例子是Session模块的RINIT，如果在php.ini中 启用了Session模块，那在调用该模块的RINIT时就会初始化$_SESSION变量，并将相关内容读入；RINIT方法可以看作是一个准备过程， 在程序执行之间就会自动启动。

一个典型的RINIT方法如下：

PHP_RINIT_FUNCTION(extension_name) {
}

这一步，你觉得又该干点啥好呢？

一个请求到达你不想做什么吗？

当然是看看有没有http_head攻击了，有没有ip黑名单等等，发挥你的想象力吧。

### 3.3.3 PHP关闭第一步
如同PHP启动一样，PHP的关闭也分两步。一旦页面执行完毕（无论是执行到了文件末尾还是用exit或die函数中止），PHP就会启动清理程序。它会按顺序调用各个模块的RSHUTDOWN方法。 RSHUTDOWN用以清除程序运行时产生的符号表，也就是对每个变量调用unset函数。

一个典型的RSHUTDOWN方法如下：

PHP_RSHUTDOWN_FUNCTION(extension_name) {
}

这一步，真没啥好做的呢。

### 3.3.4 PHP关闭第二步
最后，所有的请求都已处理完毕，SAPI也准备关闭了，PHP开始执行第二步：PHP调用每个扩展的MSHUTDOWN方法，这是各个模块最后一次释放内存的机会。

一个典型的RSHUTDOWN方法如下：

PHP_MSHUTDOWN_FUNCTION(extension_name) {
}

这一步，你的插件都卸载了，当然是释放资源了。

这样，整个PHP生命周期就结束了。要注意的是，只有在服务器没有请求的情况下才会执行“启动第一步”和“关闭第二步”。

好了说了这么多，说点废话吧，php zend引擎看着开发简单，其实php每个版本基本都要重新开发一次，因为php底层zend_op结构体一直在不断变化字段，虽然php提供了很多宏，但是宏也在变啊，没办法，苦逼的看每个版本的代码，然后都改改吧，还好主要的架构和思路是不变的，算是不幸中的万幸^_^。

说了php的rasp，那么在简单说说java的rasp吧，其实java rasp就是java的 aop技术，熟悉这个技术的，开发rasp分分钟的事情哦。

Java的AOP主要可以从几个层面来实现：

  ● 编译期

  ● 字节码加载前

  ● 字节码加载后

在编译期进行AOP织入，一般需要编写静态代理，导致灵活性差，对原有的应用代码有修改，rasp的核心思想是不改变现有任何代码结构。

在字节码加载后进行AOP织入，一般使用动态代理，为接口动态生成代理类。动态代理虽然灵活性高，但仍然需要使用相关的类库，进行动态代理的配置，并融合到应用的源代码中，不是理想的解决方案。

最后只剩下了在字节码加载前进行AOP织入。在字节码加载前进行织入，一般有两种方法，重写ClassLoader或利用Instrumentation。如果重写ClassLoader，仍然对现有代码进行了修改，不能做到对应用无侵入。所以只有利用Java的Instrumentation。

一句话ClassFileTransformer+ASM实现java rasp。

3.4 RASP WEB UI设计


![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/26.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/26.png


![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/27.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/27.png

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/28.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/28.png

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/29.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/29.png

![](https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/30.png)
https://raw.githubusercontent.com/wiki/xianlimei/liaixian11030/30.png

3.5 RASP相关代码
还是那句话，等笔者更新github^_^.