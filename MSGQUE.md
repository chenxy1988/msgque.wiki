**Welcome to the msgque wiki!**

This is a mothod for multi-thread communication under linux.


Should you have any questions, pls. do not hesitate to contact xiangyu.chen@aol.com 


[Howto]

There is a sample program for message queue demo.

Compile this demo:

1. copy main.c from $(SRCROOT)/samples/quickstart/ to $(SRCROOT)

2. gcc -o demo src/msgque.c src/msgque.h main.c -lpthread -Wall

3. run ./demo

