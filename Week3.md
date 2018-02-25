Introduction
In this lab session you will be introduced to the Message Passing Interface (MPI). MPI is a standardized and portable message-passing system which allows a user to write a program in a familiar language, such as C, C++, or FORTRAN and carry out a computation in parallel on a wide variety of parallel computing architectures. MPI supports both point-to-point and collective communication for programming parallel computers.

MPI provides a rich range of abilities. The following basic concepts will help in understanding and providing context for all of those abilities and help you to decide what functionality to use while writing your lab programs.

First step to building an MPI program is including the MPI header files with

#include <mpi.h>
Before starting to code, the MPI environment must be initialized with:

MPI_Init(int* argc, char*** argv);
Here you are passing the command line arguments to MPI. MPI may modify those values and remove some of them added by MPI itself.

During MPI_Init, all of MPI’s global and internal variables are constructed. For example, a communicator is formed around all of the processes that were spawned, and unique ranks are assigned to each process. The MPI communicator can be references by MPI_COMM_WORLD.

In SPMD programming model, processes do different task based on the number of processors and their own rank (ID) within that group of processors. After MPI_Init, you can get the number of processors and the rank of a process by

MPI_Comm_size(MPI_Comm communicator, int* size);
MPI_Comm_rank(MPI_Comm communicator, int* rank);
MPI_Comm_size returns the size of a communicator. MPI_COMM_WORLD (which is constructed for us by MPI) encloses all of the processes in the job, so this call should return the number of processes that were requested for the job.

MPI_Comm_rank returns the rank of a process in a communicator. Each process inside of a communicator is assigned an incremental rank starting from zero. The ranks of the processes are primarily used for identification purposes when sending and receiving messages.

The final call before exiting an MPI program is:

MPI_Finalize();
MPI_Finalize is used to clean up the MPI environment. No more MPI calls can be made after this.

For compiling, linking, and running MPI programs, we need to pass a set of flags to the compiler, include appropriate headers, and link to the right libraries. MPI provides compiler wrappers that take care of setting the right environment: mpicc is a wrapper around the C compiler and  mpic++/mpicxx is a wrapper around C++ compiler. To understand the full list of options that the wrapper passes on to the backend compiler, we can use the command

mpicc -show
mpic++ -show
You can create a macro MPICXX in your makefile for the the wrapper compiler and use the following rule to compile the MPI code

mpi_hello_world: mpi_hello_world.cc
    ${MPICXX} -o mpi_hello_world mpi_hello_world.cc
After compiling the code successfully, we can execute the program using mpirun binary from the installation

mpirun -n 4 ./mpi_hello_world
where -n sets the number of MPI processes to 4.

Revisiting the example job script from the first lab. The number of MPI processors should be proportional/equal to the number of tasks that are requested to gain any speedup. Also, setting  cpus-per-task, nodes, and similar variables gives you extra control for resource allocation.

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
#!/bin/bash

#SBATCH --time=0:05:00
#SBATCH -o axpy-%j.out
#SBATCH -e axpy-%j.err
#SBATCH --qos debug

# advise task manager that maximum of 4
# tasks/processes may be spawned
#SBATCH --ntasks 4

# run the program
mpirun -n 4 ./mpi_hello_world
Task

List all the options that mpicxx wrapper passes to C++ compilers.

Write a simple program to print hello world for each of the ranks. Make sure to use makefile. For instance, running your code on 4 processor should produce

Hello from processor 0 of 4
Hello from processor 2 of 4
Hello from processor 3 of 4
Hello from processor 1 of 4
MPI Send and Receive
Sending and receiving messages are the two most foundational concept of MPI. MPI’s send and receive calls operate in the following manner. First, process A decides a message needs to be sent to process B. Process A then packs up all of its necessary data into a buffer for process B. After the data is packed into a buffer, the communication device (which is often a network) is responsible for routing the message to the proper location. The location of the message is defined by the process’s rank.

Even though the message is routed to B, process B still has to acknowledge that it wants to receive A’s data. Once it does this, the data has been transmitted. Process A is given acknowledgment that the data has been transmitted. We will talk more about the different variations to send and receive functions in next week’s lab.

Let’s take look at syntax for send and receive functions:

MPI_Send( void* data, int count, MPI_Datatype datatype,
          int destination, int tag, MPI_Comm communicator)
Do not get intimated by number of arguments for the functions, they become easier to remember once you start coding MPI programs, since almost every MPI call uses similar syntax.

First argument is the data buffer which needs to be sent.
Second argument describe the count of the data in the buffer.
Third argument tells MPI about the type of elements that reside in the buffer. For information on MPI_Datatype.
Fourth argument specifies the rank of the destination (receiving process).
Fifth argument tells about the tag associated with the message. Tags are useful when process A might have to send many different types of messages to B. Instead of B having to go through extra measures to differentiate all these messages, MPI allows senders and receivers to specify message IDs with the message (known as tags). When process B only requests a message with a certain tag number, messages with different tags will be buffered by the network until B is ready for them.
The sixth argument specifies the MPI communicator
MPI_Recv( void* data, int count, MPI_Datatype datatype,
          int source, int tag, MPI_Comm communicator,
          MPI_Status* status)
All the arguments in receive are as described for the send function. The extra last argument provides information/status about the received message.

The following code snippet demonstrates the usage of MPI send and receive functions.

// To find out rank
int rank;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);

// To find out size
int size;
MPI_Comm_size(MPI_COMM_WORLD, &size);

MPI_Status st;
if (rank == 0) {
    int a = 123;
    MPI_Send(&a, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
} else if (rank == 1) {
    int b;
    MPI_Recv(&b, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, &st);
    std::cout<<"Process 1 received number "<<b<<" from process 0\n";
}
Task

Write an MPI program w04/local-max.cc to read a set of arrays from a file and compute their maximum. Each line in the file is a space-separated list of integers. Numbering the lines from zero, line k in the file is read by processor ranked k. Each processor computes and prints the maximum of its local array. The file name is passed as command line argument.

We are providing these utility/functions in the assignment repository:

Input generator: Compile w04/generate-array.cc in the repository and use the executable to generate input data. The following generates a file with 4 lines and 12 numbers in each line:

./generate-array.exe 4 12 > array.txt
File I/O: use the function declared in w04/slurp_file.h to read a whole line of a text file. It puts the data in a std::vector.

Extend above code to calculate the global maximum of the whole array, by making process k receive a partial maximum from processor k+1 (right), comparing the local and the received vales, and sending the maximum of the two to the process ranked k−1 (left). Processor 0 prints the maximum. Name the file as w04/systolic-max.cc.

Use a similar idea for matrix-vector multiplication of an n×n matrix A with a vector x. Each line of the file holds a column of A and the last line is vector x.

Divide the matrix column-wise between processors and compute the local matrix-vector multiply (with the proper segment of x). Receive an array form the right, add the received value to the locally computed, and forward the sum to left. Processor 0 has the final matrix-vector multiply. Do not assume that n is divisible by p.

To clarify the algorithm, let q=n/p (integer in this paragraph), and r denoted the processor rank. If we denote Br=A[:,rq:(r+1)q] and wr=x[rq:(r+1)q] then

y=Ax=∑r=0p−1Brwr.

Name the file as w04/systolic-matvec.cc

Read Amdahl’s Law in the Multicore Era (also posted on class website) and write a one paragraph summary/evaluation. We will discuss the paper this in Thursday class, September 28—be prepared.

Credits: 50 points.
Due: Friday, September 29, 5pm.