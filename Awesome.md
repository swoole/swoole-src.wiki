## Framework
* [Tencent-TSF](https://github.com/tencent-php/tsf) 腾讯公司推出的PHP协程框架，基于Swoole+PHP Generator实现Coroutine，可以像Golang一样用协程实现高并发服务器。
* [Zan PHP framework](https://github.com/youzan/zan) Zan是基于PHP协程的网络服务框架，提供最简单的方式开发面向C10K+的高并发HTTP服务或SOA服务，底层基于swoole 提供非阻塞I/O服务。
* [swoole_framework](https://github.com/matyhtf/swoole_framework)基于swoole扩展开发的通用后端服务框架，包含了内置PHP应用服务器、FastCGI、WebSocket、Web框架等丰富的功能特性
* [zphp](https://github.com/shenzhe/zphp)一个极轻的的，专用于游戏(社交，网页，移动)的服务器端开发框架.提供高性能实时通信方案。zphp使用swoole作为底层网络通信的框架。
* [zapi](https://github.com/keaixiaou/zapi) 基于swoole+generator的http api轻量级框架。框架在zphp框架的基础上实现异步非阻塞，内置mysql、redis异步客户端的连接池，内置http异步客户端，近乎同步的写法，却是异步的调用，性能强悍
* [swoole-yaf](https://github.com/LinkedDestiny/swoole-yaf) 结合PHP的Yaf框架和Swoole扩展的高性能PHP Web框架
* [Swoole-Yaf](https://github.com/wenjun1055/swoole-yaf) 将Yaf框架和Swoole扩展提供的HttpServer结合在一起，server和框架高度结合形成超高性能的组合
* [ciswoole](https://github.com/smalleyes/ciswoole) CodeIgniter 2.2 with Swoole_Http_Server
* [owl-mvc](https://github.com/yeaha/owl-mvc) 基于 swoole_http_server 的一套PHP  MVC框架
* [hprose/hprose-php](https://github.com/hprose/hprose-php) 高性能远程对象调用服务，PHP 版本底层使用 swoole 实现了 http，https，tcp，tcp6，websocket， unix socket 服务器和 tcp，tcp6，unix socket 客户端。
* [yiiSwoole](https://github.com/kcloze/yiiSwoole) Yii 1.1.16 with Swoole Http_Server，In high-concurrency situations,will be better than php-fpm
* [Dora-RPC](https://github.com/xcl3721/Dora-RPC) 是基础swoole实现的轻量级高性能RPC框架，支持同步/异步调用，拥有有多任务并发及长链接维持特性
* [Blink](https://github.com/bixuehujin/blink) 是一个为构建 “long running” 服务而生的 Web 微型高性能框架，它为构建 Web 应用程序提供简洁优雅的API，尽量的减轻我们的常规开发工作
* [swPromise](https://github.com/coooold/swPromise) 基于swoole的PHP promise框架
* [Aurora](https://github.com/zxz054321/aurora) 是一个建立在 Lightning 之上的高性能高并发框架，为追求极限性能而打造，底层由Phalcon + Swoole组合驱动，适用于需要支持高并发的场景，如API 接口、微服务等。

Tool
---
* [SMProxy](https://github.com/louislivi/smproxy) 一个基于mysql协议，swoole 开发的mysql数据库连接池。将数据库连接作为对象存储在内存中，当用户需要访问数据库时，首次会建立连接，后面并非建立一个新的连接，而是从连接池中取出一个已建立的空闲连接对象。使用完毕后，用户也并非将连接关闭，而是将连接放回连接池中，以供下一个请求访问使用。而连接的建立、断开都由连接池自身来管理。同时，还可以通过设置连接池的参数来控制连接池中的初始连接数、连接的上下限数以及每个连接的最大使用次数、最大空闲时间等等。也可以通过其自身的管理机制来监视数据库连接的数量、使用情况等。超出最大连接数会采用协程挂起 等到有连接关闭再恢复协程继续操作。能够大幅度降低数据库压力，提升数据库操作效率。
    ```
    支持读写分离
    支持数据库连接池，能够有效解决PHP带来的数据库连接瓶颈
    支持SQL92标准
    遵守Mysql原生协议，跨语言，跨平台的通用中间件代理。
    支持多个数据库连接，多个数据库，多个用户，灵活搭配。
    支持mysql事物
    采用协程调度
    支持 HandshakeV10 协议版本
    完美兼容mysql5.6-5.7
    兼容各大框架，无缝提升性能
    ```
* [swoole-ide-helper](https://github.com/EagleWu/swoole-ide-helper) 在IDE下自动识别swoole 扩展的类、函数、宏，自动补全函数名
* [redis-async](https://github.com/swoole/redis-async) 基于swoole开发的异步Redis+连接池，性能非常强劲。使用redis-async开发的Web应用，QPS可以高达3.5万QPS，超过php-fpm+php-redis扩展性能的10倍。
* [mysql-async](https://github.com/swoole/mysql-async) 基于swoole扩展开发的异步MySQL类库，内置连接池和SQL任务排队机制
* [swoole-crontab](https://github.com/osgochina/swoole-crontab) 基于swoole的定时器程序，支持秒级处理.
异步多进程处理。完全兼容crontab语法，且支持秒的配置
* [swoole-vmstat](https://github.com/smalleyes/swoole-vmstat) 运用swoole在浏览器更友好的实现vmstat
* [DHT](https://github.com/ylqjgm/DHT) 使用swoole编写的DHT爬虫程序，可正常获取infohash
* [swoole-linux-dash](https://github.com/smalleyes/swoole-linux-dash) 运用swoole友好的实现Linux dash性能监控工具集合（uptime,free等）
* [Plumber](https://github.com/Footstones/Plumber) 消息队列beanstalk的Worker守护进程
* [GitHook](https://github.com/wenjun1055/githook) Git钩子程序，Github/Bitbucket repo 在某个分支发生 push 行为的时候，自动触发一段脚本重启swoole server
* [swoole-server-manager](https://github.com/df007df/swoole-server-manager) 常驻服务管理框架

Protocol
----
- [SMProxy](https://github.com/louislivi/smproxy) 一个基于mysql协议，swoole 开发的mysql数据库连接池。将数据库连接作为对象存储在内存中，当用户需要访问数据库时，首次会建立连接，后面并非建立一个新的连接，而是从连接池中取出一个已建立的空闲连接对象。使用完毕后，用户也并非将连接关闭，而是将连接放回连接池中，以供下一个请求访问使用。而连接的建立、断开都由连接池自身来管理。同时，还可以通过设置连接池的参数来控制连接池中的初始连接数、连接的上下限数以及每个连接的最大使用次数、最大空闲时间等等。也可以通过其自身的管理机制来监视数据库连接的数量、使用情况等。超出最大连接数会采用协程挂起 等到有连接关闭再恢复协程继续操作。能够大幅度降低数据库压力，提升数据库操作效率。
    ```
    支持读写分离
    支持数据库连接池，能够有效解决PHP带来的数据库连接瓶颈
    支持SQL92标准
    遵守Mysql原生协议，跨语言，跨平台的通用中间件代理。
    支持多个数据库连接，多个数据库，多个用户，灵活搭配。
    支持mysql事物
    采用协程调度
    支持 HandshakeV10 协议版本
    完美兼容mysql5.6-5.7
    兼容各大框架，无缝提升性能
    ```
- [swoole_mqtt_php](https://github.com/xavier-chen/swoole_mqtt_php) 基于swoole实现的mqtt协议消息通信服务器
- [syar](https://github.com/stcer/syar) 基于swoole实现的yar服务, php7 + swoole的性能超强。
- [FastCGI协议](https://github.com/swoole/framework/blob/master/libs/Swoole/Protocol/FastCGI.php) 基于swoole的FastCGI服务器实现
* [Comet协议](https://github.com/swoole/framework/blob/master/libs/Swoole/Protocol/CometServer.php) 基于swoole的Http长轮循，Comet服务器实现
* [RPC/SOA服务器](https://github.com/matyhtf/swoole_framework/blob/master/examples/soa_server.php)
* [PHP-ftp-server](https://github.com/matyhtf/swoole_framework/blob/master/examples/ftp_server.php) 基于swoole扩展开发的高性能FTP服务器，支持主动被动模式、虚拟目录。性能非常好，可用于生产环境。

