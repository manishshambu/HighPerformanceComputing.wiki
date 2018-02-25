Introduction
In this lab session we will go over the basic concepts about pthreads library and their use in practical cases. POSIX Threads, usually referred to as pthreads, is an execution model that exists independently from a language, as well as a parallel execution model. Similar to OpenMP, pthreads is not a programming language (such as C or Fortran). Pthreads specifies a library that can be linked with C/C++ programs. However, pthreads API is only available on POSIX systems, i.e., Linux, Mac OS X, Solaris, HPUX, etc.

We will also discuss the GNU Make tool—an important tool for build automation of large projects. If you find these topics new, spend some time and carefully read the linked document to familiarize yourself with these tools.

GNU make
GNU make is a build automation tool which aids in simplifying building program executables that may need various modules. To determine how the modules need to be compiled or recompiled together, make takes the help of user-defined makefiles.

A makefile typically consists of many entries. Each entry has:

A target (usually a file)
Set of dependencies (files which the target depends on)
Set of action (i.e., commands to run), based on the target and dependencies. The final result of actions is expected to be the target.
The typical syntax looks like

target: dependencies
    action
Note that, in makefile action commands have to be indented by a TAB.

Let’s take an example for following code consisting of main.cc, message.h, and message.cc:

1
2
3
4
5
6
7
8
9
10
11
12
// main.cc
#include "message.h"
#include <cstdlib>

using namespace std;

int main(){
  message m;
  m.printMessage();

  return 0;
}
1
2
3
4
5
6
7
8
9
10
// message.h
#ifndef MESSAGE_H
#define MESSAGE_H

class message{
public:
  void printMessage();
};

#endif //MESSAGE_H
1
2
3
4
5
6
7
8
// message.cc
#include "message.h"
#include<iostream>
using namespace std;

void message::printMessage(){
  cout<<"Makefile example\n";
}
To build the executable for this simple code, we need to compile main.cc and message.cc to object files and link them to build the executable. We will write a makefile to express and automate these steps.

Let’s start with the simple rule where we express the dependency of the executable output on  main.o and message.o (we’ll create these in next step) changes.

output: main.o message.o
    g++ -o output main.o message.o -I.
Now let’s write the rule for compiling main.o and message.o:

main.o: main.cc
    g++ -c -o main.o main.cc -I.

message.o: message.cc message.h
    g++ -c -o message.o message.cc -I.
For many of the typical rules (e.g., generating object files), GNU make has implicit rules already available. In case we do not define the rules for main.o and message.o, make will automatically generate them based on the following implicit rule:

<file>.o: <file>.cc
    ${CXX} ${CPPFLAGS} ${CXXFLAGS} -c -o <file>.o <file>.cc
There are numerous implicit rules with specific target pattern and prerequisite patterns. Refer to the Catalog of built-in rules for the whole list of implicit rules.

Macros and Variables
The make program allows you to use variables or macros (in some other versions of make, variables are called macros). Macros are defined in a makefile as = pairs. For example

CC=gcc
CFLAGS=-I.
objects=program.o foo.o utils.o
Variables in make can come from the environment in which make is run. Every environment variable that make sees when it starts up is transformed into a make variable with the same name and value. However, an explicit assignment in the makefile, or a command line argument, overrides the environment (e.g., make CXX=g++).

As we saw in the implicit rule for the object file above, makefile uses some standard macros in implicit rules. For instance if you would like to use icpc to compile C++ file, it is sufficient to set  CXX=icpc.

There is a set of automatic variables defined within each pattern:

$@ is the name of the target.
$? is the names of the changed dependents.
$< is the name of the related file that caused the action.
$* is the prefix shared by target and dependent files.
Upon using the macros, and the % symbol (that serves as a wildcard in the pattern rule) our makefile will simplify to

1
2
3
4
5
6
7
8
9
10
CXX=g++ #better to be defined in the environment
CXXFLAGS=-I.
HEADERS=message.h
OBJS=main.o message.o

%.o: %.cc ${HEADERS}
    ${CXX} ${CPPFLAGS} ${CXXFLAGS} -c -o $@ $<

output: ${OBJS}
    ${CXX} ${CXXFLAGS} -o $@ $^
With a bit of work, we can remove the %.o target because we are almost replicating the implicit rule for object files (the extra bit is dependency on ${HEADERS}). We can achieve that by using multiple rules feature of make, a topic beyond today’s activity.

Built-in target names
There are certain names that have special meanings if they appear as targets, such as .PHONY,  .DEFAULT, .SECONDARY, .DELETE_ON_ERROR. For example

# run clean every time (even when there is a file with name clean)
.PHONY: clean

 clean:
    -${RM} *.o *.exe
PThreads
Synchronization with Semaphore
A semaphore is a counting and signaling mechanism. We use it to allow threads gain access to a specified number of items.

The different between semaphore and mutex (mutual exclusion) is that a mutex variable is locked and unlocked by the same thread. On the other hand, a semaphore can be (and typically is) incremented and decremented by different threads.

There are 4 basic semaphore functions, but unlike most of the functions which start with pthread_, semaphore functions start with sem_.

int sem_init(sem_t *sem, int pshared, unsigned int val) initializes a semaphore object pointed by sem, sets its sharing option (between forked processes), and gives it an initial integer value. The pshared parameter controls the type of semaphore. If the value of pshared is 0, the semaphore is local to the current process, i.e. private to a single process with all its threads. Otherwise, the semaphore may be shared between processes. The third parameter is the value with which to initialize the semaphore. A semaphore created by a call to sem_init() is destroyed with a call to sem_destroy().

int sem_post(sem_t *sem) atomically increases the value of the semaphore by 1.

int sem_wait(sem_t *sem) atomically decreases the value of the semaphore by 1, but always waits until the semaphore has a nonzero count first. Therefore, we call sem_wait on a semaphore with a value of 2, the thread decrements the semaphore to 1 and returns. If we call it on a semaphore with a value of 0, the function call blocks until some other thread has incremented the value so that it is no longer 0. If two thread are both waiting in  sem_wait for the same semaphore to be nonzero and it is incremented once by a third process, only one of the two waiting process will get to decrement the semaphore and continue while the other will remain waiting.

int sem_trywait(sem_t *sem) return immediately either having decremented the semaphore or if the semaphore is already zero. This call is non-blocking.

int sem_destroy(sem_t *sem) tidies up the semaphore when we have finished with it. This function takes a pointer to a semaphore and tidies up any resources that it may have. If we attempt to destroy a semaphore for which some thread is waiting, we get an error.

Note that semaphores are not part of Pthreads. Hence, it’s necessary to add the following preprocessor directive to any program that uses them:

#include <semaphore.h>
Producer-Consumer Problem
The producer-consumer (or bounded buffer) problem is computational abstraction of the collaboration between producers and consumers of tasks communicating through a bounded buffer. There are two main considerations for this problem

Producers cannot add items to the buffer if it is full. Addressing this needs some form communication between producers and consumers to signal that the buffer has space.

When there are multiple producer or consumers, no item should be lost, overwritten, or consumed twice. This requires coordination amongst producers/consumers.

This arrangement occurs in many places within real systems. For example, in a multithread web server, a producer puts HTTP requests into a work queue; a thread pool of consumers each take a request out of the work queue and process the request.

In this section, we will address this problem using Semaphores with pthreads.

To start, suppose we have only two threads, a producer and a consumer, and that the producer just writes some number of integers into the buffer which the consumer removes from the buffer and prints to stdout:

0
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
// file: pc.cc
#include <pthread.h>
#include <cstdio>
#include <cstdlib>

#define BSZ 5

int buffer[BSZ];
int fill = 0;
int use  = 0;

void put(int value) {
    buffer[fill] = value;
    fill = (fill + 1) % BSZ;
}

int get() {
    int tmp = buffer[use];
    use = (use + 1) % BSZ;
    return tmp;
}

// specific signature required by pthread_create
void* producer(void *args) {
    int rank  = ((int*) args)[0];
    int nprod = ((int*) args)[1];
    fprintf(stderr,"Starting producer thread id=%d, num_product=%d\n",rank, nprod);
    int i;
    for (i = 0; i < nprod; i++) {
        put(rank*nprod+i);
    }
}

// specific signature required by pthread_create
void* consumer(void *args) {
    int rank  = ((int*) args)[0];
    int nprod = ((int*) args)[1];
    fprintf(stderr,"Starting consumer thread id=%d, num_product=%d\n",rank, nprod);
    int i;

    for (i = 0; i < nprod; i++) {
        int b = get();
        printf("%0.5d\n",b);
    }
}

int main(int argc, char *argv[])
{
    if(argc < 2 ){
        printf("Needs an argument for number of products.\n");
        return 1;
    }
    int num_product = atoi(argv[1]);
    int np = 1;
    int nc = 1;

    // Creating and starting threads
    pthread_t *pGroup = new pthread_t[np];
    pthread_t *cGroup = new pthread_t[nc];

    // Packaging thread arguments
    int *pArgs = new int[2*np];
    int *cArgs = new int[2*nc];

    for (int i(0);i<np;++i){
        pArgs[2*i  ] = i; // thread ID
        pArgs[2*i+1] = num_product;
        pthread_create(pGroup+i, 0, producer, (void*) (pArgs+2*i));
    }

    for (int i(0);i<nc;++i){
        cArgs[2*i  ] = i; // thread ID
        cArgs[2*i+1] = num_product;
        pthread_create(cGroup+i, 0, consumer, (void*) (cArgs+2*i));
    }

    for (int i(0);i<np;++i)
        pthread_join(pGroup[i], NULL);

    for (int i(0);i<nc;++i)
        pthread_join(cGroup[i], NULL);

    fprintf(stderr,"All threads joined, shutting down\n");
    delete[] pGroup;
    delete[] cGroup;
    delete[] pArgs;
    delete[] cArgs;

    return 0;
}
In main(), we created the two threads, assigned them a rank, and passed both the rank and number of products to them through pthread_create. We then wait for them to finish.

If we run the code with ./pc.exe 10, what we would like to get is the producer producing 0, 1, 2, 3, and 4, and the consumer printing them in that order. However, without synchronization, we may not get the expected output, for example we may get

$ ./pc.exe 10
Starting producer thread 0 with 10 product
Starting consumer thread 0 with 10 product
0
1
7
8
9
5
6
7
8
9
All threads joined, shutting down
In this instance, buffer[2], buffer[3], buffer[4] are overwritten before being consumed. To address this, we need to use semaphores.

Single producer, single consumer
To address the issue above, we need to introduces two semaphores, empty and full, to keep track of the number of empty and full slots in the buffer. Having introduced these two semaphores, the producer waits for an empty slot to add a task and consumer waits for a full slot to read.

To create these two semaphores we add the following lines to the code above at the line numbers shown on the left:

10
11
sem_t empty;
sem_t full;
55
56
57
// Creating semaphores to communicate
sem_init(&empty, 0, BSZ); // BSZ buffers are empty to begin with ...
sem_init(&full , 0, 0  ); // ... and 0 are full
Task

Add calls to sem_wait and sem_post to producer and consumer functions so that
Producers wait for empty and increase full
Consumers wait for full and increase empty
Since there is only one producer and one consumer, your code should print integers in order.
Now suppose there are multiple producers and multiple consumers, then we have a race condition. To enable multiple threads, add edit the code at indicated lines as following

48
49
50
51
52
53
54
if(argc < 4 ){
    printf("Needs four arguments num_products num_producer num_consumer.\n");
    return 1;
}
int num_product = atoi(argv[1]);
int np = atoi(argv[2]);
int nc = atoi(argv[3]);
Task

List the variables that are subject to race condition and describe the potential side effect of race condition.

Try the following shell command. It runs the executable 100 times, ignores the stderr by directing 2>/dev/null and prints the duplicate integers in the printout

for i in {1..50}; do ./pc.exe 40 2 2 2>/dev/null|uniq -cd ;done
Explain the output.
Multiple producer, multiple consumer
Imagine two producers both calling into put() at the same time. Assume producer 1 gets to run first, and just starts to fill the first buffer entry (fill = 0 and buffer[fill] = value;). Before the producer gets a chance to increment the fill counter to 1, producer 2 starts to run, and at the same line of code, it also puts its data into the 0th element of buffer, which means that the old data there is overwritten!

As we can see, what we have forgotten here is mutual exclusion. The filling of a buffer and incrementing of the index into the buffer is a critical section, and thus must be guarded carefully. So let’s use a mutex to make updates to fill and use indices critical:

//in the global scope
pthread_mutex_t lock;

//inside producer function
pthread_mutex_lock(&lock);
sem_wait
. . .
sem_post
pthread_mutex_unlock(&lock);

//inside consumer function
pthread_mutex_lock(&lock);
sem_wait
. . .
sem_post
pthread_mutex_unlock(&lock);

//inside main
pthread_mutex_init(&lock, NULL);
Task

Edit your code and add the lines above. Now, describe the execution behavior of your code

Modify the code to remove the deadlock condition you observed in the previous task. There is also no reason to use a single lock for both fill and use. Add another lock to improve your code’s performance.

Break down the code to three pieces with five files producer.h, producer.cc,  consumer.h, consumer.cc, and pc-main.cc. Put the appropriate function declaration and definition in each file (clear from the file name) and write a simple makefile for it. Submit the final code along with the makefile for the producer-consumer problem using pthreads, semaphores, and mutexes on bitbucket.

Bonus credits: 50 points.
Due: Wednesday, September 20, 3pm.

Note: Avoid checking-in unnecessary files (object file, err, or out files) in your hpc-lab repositories.