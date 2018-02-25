Iterative Solvers
October 25, 2017
Iterative solvers
Parallel matvec
Jacobi solver
Iterative solvers
In a previous assignment, you worked on many components required for iteratively solving the Poisson’s equation. In this assignment, you will build an iterative solvers.

Parallel matvec
In assignment 6, you wrote a function to evaluate the residual. Refactor that function such that you have a standalone matvec function for Laplacian operator Lh. Similar to the residual function, the matvec function communicates with other processors to bring in the value of v for the ghost nodes to compute the Laplacian.

Tasks

Collaborate as one team and write a laplacian function with the signature given below. There is a poisson repository on bitbucket where you will work together to develop the code for the matvec.
// poisson.h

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
void poisson_setup(const MPI_Comm &comm, int n,
                   MPI_Comm &grid_comm, std::vector<point_t> &x);

/*
 * @grid_comm grid communicator returned by setup
 * @n number of discretization points along each axis
 * @a value of coefficient a at points x
 * @u candidate solution
 * @lu Laplacian of u (output)
 * a,u,lu are local to the processor
 */
void laplacian(const MPI_Comm &grid_comm, int n, const std::vector<real_t> &a,
               const std::vector<real_t> &u, std::vector<real_t> &lu);
Jacobi solver
Write a Jacobi iterative solver for the Poisson’s equation based on the matvec you developed. Instead of changing the matvec and tailoring it to Jacobi, you can subtract and add the diagonal and write

Lu(L−D+D)uDu+u+u+=f,=f,=f−(L−D)u,=D−1[f−Lu+Du],=D−1[r+Du],(1)(2)(3)(4)(5)

where D=diag(L) and I used the “+” superscript to denote the next update to u. Equations (4,5) imply that you can compute the matvec Lu followed by the residual r=f−Lu. If the residual satisfies the conditions outlined below terminate, otherwise generate a new update and iterate. This way, you are only computing the matvec once per iteration.

Terminate at iteration k if ‖r‖<ϵr‖r0‖+ϵa or k>kmax. Here r is the residual, r0 is the initial residual, ϵr is the relative tolerance, and ϵa is the absolute tolerance.

Write a Jacobi solver with the following signature:

#include <iostream>
#include <vector>
#include <functional>

typedef double real_t;
typedef void matvec_t (const std::vector<real_t>& /*input */,
                             std::vector<real_t>& /*output*/);

/*
 * @comm MPI communicator (to compute residual)
 * @mv the matvec
 * @diag diagonal component of the matvec
 * @rhs the right hand side
 * @u0 initial guess
 * @eps_r relative tolerance
 * @eps_a absolute tolerance
 * @m check residual every m iterations
 * @k_max the maximum number of iteration
 * @u_final return value
 * @k the number of iteration taken
 */
void jacobi_solver(const MPI_Comm &comm, std::function<matvec_t> mv,
                 std::vector<real_t> &diag, std::vector<real_t> &rhs,
                 std::vector<real_t> &u0, real_t eps_r, real_t eps_a, int k_max,
                 std::vector<real_t> &u_final, int &k);
When calling jacobi_solver for the Poisson’s equation, you need to make a wrapper for  laplacian that has the same signature as matvec_t. The easiest way to do that is

auto mv = std::bind(laplacian, grid_comm, n, a, std::placeholders::_1,
                    std::placeholders::_2);
Tasks

Submit your implementation for this function in w09/jacobi.cc.

With ϵr=10−5 and ϵa=10−12 report the number of iterations for n=256,512,758,1024. Use p=64 and

f=sin(2πx)sin(12πy)sin(8πz).

Note that for n=1024 you are solving a system with more than one billion unknowns.

Credits: 40 points.
Due: Wednesday, November 15, 3pm.