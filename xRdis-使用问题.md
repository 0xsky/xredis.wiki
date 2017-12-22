### 1. xRedis是线程安全的吗？还是我需要自己做一些线程锁？
   多线程下，在不同的线程访问同一个xredisclient对像，不需要加锁，内部有锁处理。

### 2. xRedis支持windows么，怎么在windows下使用？
   支持。有关在win下使用的问题，在这里总结一下：
   xredis依赖hiredis，因此需先要先在win下编译hiredis库，
   hiredis在win下编译使用，可以看下微软的：https://github.com/MSOpenTech/redis
   编译好win下的hiredis后，就可以直接在C++里使用xredis了。