MPI Topologies
October 5, 2017
Elliptic Partial Differential Equations
MPI virtual topology
Computing the residual
Elliptic Partial Differential Equations
One of the most fundamental partial differential equation (PDE) in mathematical physics is the Poisson’s equation

a(x)u(x)−Δu(x)u(x)=f(x),forx∈B,=0,forx∈∂B,(1)(2)

where Δ denotes the Laplacian operator; a(x) and f(x) are known functions. Here we assume that the domain B is the unit cube in 3D [0,1]3, and ∂B denotes the boundary of the domain B (the faces of the unit cube). This is an example of a boundary value problem. We can express the problem more compactly as

L(x)u(x)=f(x),

where L is a linear differential operator.

We can discretize the PDE using finite differences. For n discretization point along each axis, let h=1/(n−1) and xi,j,k=(ih,jh,kh) for 0≤i,j,k<n. Let ai,j,k=a(xi,j,k), fi,j,k=f(xi,j,k), and ui,j,k=u(xi,j,k). Estimating the Laplacian at interior points using a seven-point central difference we have

(Lhuh)i,j,k=ai,j,kui,j,k−ui+1,j,k+ui−1,j,k+ui,j+1,k+ui,j−1,k+ui,j,k+1+ui,j,k−1−6ui,j,kh2,(3)

for 0<i,j,k<n−1. The boundary condition, Eq. (2), implies that
u0,j,k=un−1,j,k=ui,0,k=ui,n−1,k=ui,j,0=ui,j,n−1=0,for alli,j,k.

Here, we used the subscript h to denote discretized variables or operators. This discretization casts Eq. (1) to

Lhuh=fh.

If vh is a solution candidate, we define its residual as

rh=fh−Lhvh,r=(∑ijkr2h(xijk))1/2.

Note that, the residual r is zero for the solution of the PDE.

MPI virtual topology
To facilitate the mapping of computational domains to MPI processors, MPI provides ways of creating virtual topologies. To solve the Poisson’s equation in the domain B=[0,1]3, we would like to partition the domain to a 3D grid and assign each grid box to a processors.

MPI_Cart_create creates a new MPI communicator with 2D or 3D grid topology. This will greatly simplify the communication pattern of our Poisson solver by make it much easier to find processors holding neighboring grid boxes.

Other MPI functions that are useful for a grid topology are

MPI_Dims_create creates a division of processors in a Cartesian grid. This generates the  dims argument to MPI_Cart_create.
MPI_Cart_coords return the coordinates of a processor in a Cartesian topology given its rank.
MPI_Cart_rank determines the rank of a process in a communicator given its Cartesian location.
MPI_Cart_shift returns the rank of the processes shifted up or down in the direction specified. Shifts of +1 and −1 and dimensions 0,1,2 give all six neighbors of a processor. This may return MPI_PROC_NULL when the requested neighbor does not exist, e.g., when the processor is on the corner of a grid.
Consult the MPI documentation for more detail about these functions.

After constructing the grid communicator, to send and receive messages, you need to use these functions to decide the rank of the receiver/sender.

Computing the residual
Our objective is to write a solver for the Poisson’s equation. Today, we only focus on the task of evaluating the residual for a candidate solution. In a later assignment, we will extend this code to build the solver.

Write two functions with the following signature that set up the Poisson grid and compute the residual. The function definitions are in w06/poisson.h.

typedef double real_t;

union point_t
{
    real_t coord[3];
    struct {
        real_t x;
        real_t y;
        real_t z;
    };
};

/*
 * Set up the grid communicator for the Poisson problem and samples
 * the correct portion of the domain
 *
 * @comm input communicator, typically MPI_COMM_WORLD
 * @n problem size, there are n sample points along each axis
 * @grid_comm the grid communicator (output)
 * @x sample points assigned to the current MPI process based on
 *    its grid coordinates (output)
 */
void poisson_setup(MPI_Comm &comm, int n,
                   MPI_Comm &grid_comm, std::vector<point_t> &x);

/*
 * @grid_comm grid communicator returned by setup
 * @a value of coefficient a at points x
 * @f value of rhs at points x
 * @v candidate solution at points x
 * @res the residual norm
 */
void poisson_residual(MPI_Comm &grid_comm, std::vector<real_t> &a,
                      std::vector<real_t> &f, std::vector<real_t> &v, real_t &res);
All MPI processors assign the value of the residual to res and return. Here are some comments to help you write these functions:

You have to use MPI_Cart_create to create a virtual 3D grid network topology for easier communication. poisson_setup returns the newly created communicator along with sample points in the region assigned to that processor. MPI_Dims_create and  MPI_Cart_coords are useful functions that you may use inside poisson_setup.
Each processor in the grid topology has a linear rank and a Cartesian coordinate. You should use the Cartesian coordinate of the processor to decide which points to sample.
Assume we have p=k3 processors and let m=n/k, then processor Pabc has points with index (am+i,bm+j,cm+k), where 0≤i,j,k<m,0≤a,b,c<k. Extending to the case where the number of processors is not a perfect cube is straightforward using  MPI_Dims_create.
To compute rh at a point where the finite difference stencil has nodes outside the current processor, you need to communicate the value of vh from neighboring processors. Almost all processors communicate with their six neighbors and exchange data. Some only have five, four, or three neighbors and MPI_Cart_shift returns MPI_PROC_NULL when you try to get the rank of missing neighbors.

After computing the point-wise residual, you need to do an all-to-all reduce to compute the final answer.

Order the send and receive calls so that you do not create a deadlock.

Tasks

Submit your implementation for these two functions in w06/possion.cc. Do not assume that the number of processors p is a perfect cube. However, you can safely assume that n is divisible by factors of p (returned by MPI_Dims_create)

Check the correctness of your algorithm by using known solutions of Poisson’s equations. Report the residual norm with respect to n, the residual norm r should decrease as you increase n. Use

auf=12,=sin(4πx)sin(10πy)sin(14πz),=sin(4πx)sin(10πy)sin(14πz)(12+312π2).(4)(5)(6)

Perform strong scaling analysis on poisson_residual function on a single node of Summit. Use n=200 and p=1,8,27 and p=1,4,9,16,25. Report wall-clock-time and speedup vs. number of processors.

Perform weak scaling analysis on poisson_residual function on a single node of Summit. Fix n3/p to be 27M and p=8,27,64. Report wall-clock-time and speedup vs. number of processors.

[extra] Use non-blocking communication combined with overlapping communication and computation to further speed up your code. Repeat the strong scaling test.

Credits: 65 points (+15 points for item 5).
Due: Wednesday, October 11, 3pm.