## swoole_server_create($host, $port, $mode)
create a sever,return a php resouce.<br />
$host: server bind host<br />
$port: server bind port<br />
$mode: server running mode.<br />
SWOOLE_BASE //Base mode<br />
SWOOLE_THREAD //use writer thread<br />
SWOOLE_PROCESS //use worker process<br />
<br />
## swoole_server_set($serv, $set_array)
set the server params.<br />
$serv: server resource<br />
$set_array: params<br />
poll_thread_num: reactor thread number<br />
writer_num: writer thread number<br />
worker_num: worker process number<br />
backlog: server listen backlog<br />
timeout: reactor's timeout setting<br />
<br />
## swoole_server_handle($serv, $handle_name, $handle_function)
$handle_name: callback name<br />
onStart($serv) : When server start will call this function.<br />
onConnect($serv, $fd, $reactor_id): When have a new connect, will call this function.<br />
onReceive($serv, $fd, $reactor_id, $data): When receive data, will call this function.<br />
onClose($serv, $fd, $reactor_id): When client close connection, will call this function.<br />
onShutdown($serv): When server stop, will call this function.<br />
<br />
$handle_function: php callback function<br />
<br />
## swoole_server_start($serv)
start the server.<br />
## swoole_server_send($serv, $fd, $data)
send the data to client socket.<br />
$fd: client fd.<br />
## swoole_server_close($serv, $fd, $reactor_id)
close a connect.
## swoole_getsock($fd)
convert swoole fd to a sockets resource.Swoole extension's fd is integer.Sockets extension's fd is resource.This function can can convert it.
eg: $sock = swoole_getsock(9); socket_get_option($sock);