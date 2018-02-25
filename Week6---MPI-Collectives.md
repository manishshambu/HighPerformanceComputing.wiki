MPI collectives
October 11, 2017
Introduction
Basic MPI Collectives
MPI_Scatter
MPI_Gather
MPI_Reduce
MPI_Bcast
MPI variable-size Collectives
MPI_Gatherv
MPI_Scatterv
MPI All to All
Sparse matrices
Compressed sparse row (CSR)
Introduction
In this lab session, we continue to study further new functionalities in MPI. We saw basic functions such as MPI_Init, MPI_Comm_rank, MPI_Recv, MPI_Send, etc. Today we will learn about more collectives, variable-size collectives and sparse matrices.

Basic MPI Collectives
If all processes have individual data, for instance the result of a local computation, you may want to bring that information together, for instance to find the maximum array value from last week task or the sum of all values. Conversely, sometimes one processor has information that needs to be shared with all. For these sort of operations, MPI has collectives. Following are the few most common collectives used in MPI.

MPI_Scatter
In many parallel programs, we want each process to work on a subset of the data (e.g., an array). We could accomplish this by dividing the data into chunks, and sending each chunk to one of the processes. MPI_Scatter is just the function for this

int MPI_Scatter(void* sendbuf, int sendcount, MPI_Datatype sendtype,
            void* recvbuf, int recvcount, MPI_Datatype recvtype,
            int root, MPI_Comm comm);
The root process sends data while the others receive data. Note that sendcount is number of elements sent to each process and not the size of sendbuf. MPI divides the data between everyone, including the sender.

Note that since MPI is designed for SPMD programming, all processors call the same  MPI_scatter (or other collective function) with the same signature. In scatter, only the root processor need to allocate sendbuf and set sendcount to a correct number.

MPI_Gather
The dual operator for scatter is gather, where portions of data from processors are collected into one array in one process. This can be done with MPI_Gather

int MPI_Gather(void *sendbuf, int sendcount, MPI_Datatype sendtype,
               void *recvbuf, int recvcount, MPI_Datatype recvtype,
               int root, MPI_Comm comm)
This function takes exactly the same parameters as MPI_Scatter, but goes in the opposite direction and gathers the data in the recvbuf of the root. Similar to scatter, recvcount is the number of elements for any single receive. The size of recvbuf should be recvcount times the number of processors.

MPI_Reduce
The global sum problem is an example of a reduction problem. We want to apply some operation across a set of data, and collect the result as one value. MPI_Reduce is a collective communication function. It is used to specify that some communication should happen amongst all processes. The function looks like this:

int MPI_Reduce( void *sendbuf, void *recvbuf, int count,
                MPI_Datatype datatype, MPI_Op op, int root,
                MPI_Comm comm)
Remember the recvbuf is only used by the root process, but we still must pass an argument for each process.

MPI_Bcast
If we want to simply send a value from one process to all other processes, we can do that efficiently with a broadcast operation. This is done with the MPI_Bcast function:

int MPI_Bcast( void *sendbuf, int count, MPI_Datatype datatype, int root,
               MPI_Comm comm )
A common usage of MPI_Bcast is sending input values to all processes.

The following are some other collective operations that combine the basic operations we outlined above:

MPI_Allreduce: It’s equivalent to a MPI_Reduce followed by a broadcast.
MPI_Allgather: It’s equivalent to a MPI_Gather followed by a broadcast.
MPI variable-size Collectives
In the above MPI Collectives, such as MPI_Gather and MPI_Scatter each processor received or sent an identical number of items. In many cases this is appropriate, but sometimes each processor wants or contributes a specific number of items which can be different from other processors. To accommodate that, MPI has variable-message-size versions for these collective methods.

MPI_Gatherv
MPI_Gatherv extends the functionality of MPI_Gather to permit a varying count of data from each process, and to allow some flexibility in where the gathered data is placed on the root process. It does this by changing the count argument from a single integer to an integer array.

int MPI_Gatherv( void *sendbuf, int sendcount, MPI_Datatype sendtype,
                void *recvbuf, int recvcounts[], int offset[],
                MPI_Datatype recvtype, int root, MPI_Comm comm)
Here, recvcounts is a non-negative integer array containing the number of elements that are received from each process (significant only at root) and offset is an integer array (of length group size) where element at index i specifies the displacement relative to recvbuf at which, to place the incoming data from process i.

It the responsibility of the receiver to allocate enough memory for all data and set the right offset for the incoming data from each processor to avoid overwrite.

It is typical to call MPI_Gather before MPI_Gatherv, to communicate the message size form each processor to determine the receive buffer size and the proper offset. For example,

int rank, nproc;
MPI_Comm_rank(MPI_COMM_WORLD,&rank);
MPI_Comm_size(MPI_COMM_WORLD,&nproc);

int local_size(rank+1);
int *local_data = new int[local_size];
for (int ii=0;ii<local_size;++ii) local_data[ii]=rank;

int bufsz;
int *all_data(NULL);

// the root process first aggregates the size of incoming date
// create arrays to contain size and offset information
int *local_sizes(NULL), *offsets(NULL);
if (rank == 0) {
    local_sizes = new int[nproc];
    offsets     = new int[nproc];
}

// each process contributes its info
MPI_Gather(&local_size, 1, MPI_INT, local_sizes,1, MPI_INT, 0, MPI_COMM_WORLD);

// the root constructs the offsets array to receive data
if (rank == 0) {
    offsets[0] = 0;
    for (int ii=1; ii<nproc; ++ii)
        offsets[ii] = offsets[ii-1]+local_sizes[ii-1];

    bufsz    = offsets[nproc-1]+local_sizes[nproc-1];
    all_data = new int[bufsz];
}

// final gather
 MPI_Gatherv(local_data,local_size, MPI_INT,
             all_data,local_sizes,offsets,MPI_INT, 0, MPI_COMM_WORLD);

if (rank == 0) {
    for (int ii=0; ii<bufsz; ++ii)
        printf("data[%d]=%d\n",ii,all_data[ii]);
}

delete[] local_sizes;
delete[] offsets;
delete[] all_data;
There is MPI_Allgatherv collective which is equivalent to an MPI_Gatherv followed by a broadcast.

MPI_Scatterv
MPI_Scatterv extends MPI_Scatter in a similar manner. It scatters a buffer in parts to all processes in a communicator.

int MPI_Scatterv( void* sendbuf, int sendcounts[], int offset[],
                  MPI_Datatype sendtype, void* recvbuf, int recvcount,
                  MPI_Datatype recvtype, int root, MPI_Comm comm)
MPI All to All
The all-to-all call is a generalization of a scatter and a gather. Every process is scattering an array of data, and every process is gathering an array of data. It can also be seen as an extension of  MPI_Allgather to the case where each process sends distinct data to each receiver. There is also a v variant of this routine.

MPI_Alltoall is very useful in applications like matrix transposes or Fast Fourier Transforms (FFTs), etc.

Sparse matrices
A matrix in which most of the elements are zero, is referred as Sparse matrix. Operations and algorithms used for standard matrix structures are inefficient and slow when applied to large sparse matrices as processing and memory are wasted on the zeroes. Therefore, It is beneficial and often necessary to use specialized algorithms that take advantage of the sparse structure of the matrix. Sparse data is by nature more easily compressed and thus require significantly less storage.

Compressed sparse row (CSR)
The compressed sparse row format represents a sparse mxn matrix M by three (one-dimensional) arrays, that respectively contain nonzero values of M, their column indices and the row pointers. Letting Nz denote the total number of nonzero elements in M.

data is of length Nz and holds all the nonzero entries of M in a row-major fashion.
column contains the column index in M of the corresponding element of data and is of length Nz as well.
row_ptr is of length m+1. Element i has the index for the start of row i in the other two arrays. The last element is row_ptr[0]+Nz.
For example, the matrix

M=⎡⎣⎢⎢⎢⎢a00f0c00b0e00d00⎤⎦⎥⎥⎥⎥

can be stored as

data = [ a, b, c, d, e, f ]

column = [ 0, 2, 1, 3, 2, 0 ]

row_ptr = [ 0, 2, 4, 5, 6 ]

Task

Given a sparse m×n matrix A that is stored row-wise among p processors, we would like to compute its transpose B=AT. Matrix B is also expected to be in CSR format and distributed row-wise (similar to A).

Each processor owns m/p rows of A and n/p rows of B. On each processor, the three CSR arrays for A correspond to the (m/p)×n submatrix owned by that processor. To get the row index of an element in A, the row number from local CSR should be offset by rm/p, where r is the processor rank.

You need to use some of the MPI collective operators that we discussed today to perform this task.

It may be easier to use an intermediate storage scheme, such as coordinate format, for transposing. The bookkeeping is easier if you follow these steps:

Put the local submatrix in coordinate format.
Locally compute the transpose of the submatrix in coordinate. format, at this stage each processor holds n×m/p column submatrix of B.
Use MPI collectives to communicate the rows to the destination processor. After this, each processor holds the correct n/p×m submatrix of B..
Put the local submatrix back in CSR format.
We are providing the following (base) class for storing local matrices and a utility function  sort_index, which may be useful when switching between CSR and coordinate formats. In coordinate format, elements may be ordered arbitrarily in contrast to CSR where elements are ordered in a row-major fashion. You need to pass -std=c++11 flag to the compiler for this code.

Apart from transpose, you can add/implement any other function that you need in  sparse class.

Credits: 60 points.
Due: Wednesday, October 25, 3pm.

#include <vector>

typedef double data_t;

/*
 *  Returns the shuffling index set such that v[idx] is sorted
 */
void sort_index(const std::vector<size_t> &v, std::vector<size_t> &idx){

    size_t n(0);
    idx.resize(v.size());
    std::generate(idx.begin(), idx.end(), [&]{ return n++; });
    std::sort(idx.begin(), idx.end(), [&](size_t ii, size_t jj) { return v[ii] < v[jj]; } );
}

class sparse {
  public:
    enum storage_type {CSR, COO};
    std::vector<data_t> data;
    std::vector<size_t> column;
    std::vector<size_t> row;

    size_t m,n; /* (local) matrix dimensions */
    storage_type type;
    sparse(size_t m, size_t n, storage_type t = CSR);
    void transpose(sparse &B) const; /* returns transpose in B */
};

sparse::sparse(size_t m, size_t n, storage_type t) :
    m(m), n(n), type(t) {}