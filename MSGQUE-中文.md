这是一个为linux 多线程通信的消息队列。


接收采用阻塞的形式，理论上讲，一个队列缓存足够的消息，至少目前为止在我所有的项目中是够用的，如果有啥建议直接给我留comments或是发邮件给我 xiangyu.chen@aol.com


简单的测试

在samples目录下有个简单的例子，一看就明白

编译：

拷贝 $(SRCROOT)/samples/quickstart/main.c 到 $(SRCROOT)

gcc -o demo src/msgque.c src/msgque.h main.c -lpthread -Wall

./demo
