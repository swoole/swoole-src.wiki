# Server
```php
use Swoole\Server;

$serv = new Server('127.0.0.1', 9501);
$serv->set(array(
    'worker_num' => 8,   //工作进程数量
    'daemonize' => true, //是否作为守护进程
));
$serv->on('connect', function ($serv, $fd){
    echo "Client:Connect.\n";
});
$serv->on('receive', function ($serv, $fd, $from_id, $data) {
    $serv->send($fd, 'Swoole: '.$data);
    $serv->close($fd);
});
$serv->on('close', function ($serv, $fd) {
    echo "Client: Close.\n";
});
$serv->start();
```

## Methods

* `Server::listen(string $host, int $port, int $type)`
* `Server::set(array $options)`
* `Server::on(string $eventName, callable $callback)`
* `Server::start()`




