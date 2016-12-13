## Compile

```shell
git clone https://github.com/swoole/swoole-src.git
cd swoole-src
phpize
./configure
make && make install
```


Add `extension=swoole.so` to your `php.ini`.

## PECL

```shell
pecl install swoole
```