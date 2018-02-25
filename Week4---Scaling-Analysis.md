Scaling Analysis
September 27, 2017
In previous assignments, you worked on OpenMP implementations of quicksort and histogram. This week, you perform scaling analysis for these algorithm.

The implementation for quicksort and histogram are in assignments/w02/src. test_* are the drivers that generate random input for function calls and accept command-line arguments.

To properly set the environment, always do source config.summit.rc on compile or execute nodes.

Tasks

Investigate the code for both histogram and quicksort and write a short summary for each. Describe the difference between your implementation and these.

Repeat the scaling runs on Summit for both programs

For quicksort, perform strong and weak scaling analysis on a single node on Summit (set OMP_NUM_THREADS to 1, 2, 4, 8, 12, 16, 20, 24). For weak scaling use grain sizes of 1M and 10M long integer per thread. For strong scaling, work with a problem of size (number of physical cores) × {1M,10M}. Report your scaling analysis as plots of wall-clock-time versus number of cores.

For histogram, plot the wall-clock time with respect to number of thread (varied as above) for n=1E2,1E5,1E9 and number of bins  num_bins=10,1E3,1E4 with two data sets:
Uniformly distributed doubles between [0,1].
Uniformly distributed doubles between [0,1] and an outlier with value equal to num_bins (passing the third command line argument to test_histogram.exe generates this case).
Make sure you set cpus-per-task to 24 in your job file. Shell for loop is a quick way to get most of the runs you need, e.g.,

# Strong scaling
$ for i in {1,2,4};do export OMP_NUM_THREADS=$i; ./test_quicksort.exe 1000000;done
# Weak scaling
$ for i in {1,2,4};do export OMP_NUM_THREADS=$i; ./test_quicksort.exe $((1000000*$i));done
In quicksort.cc there are hard-coded variables that control the flow of code. Namely

#define NWS 5e4   /* minimum size for workshare  */
#define NTSK 5e4  /* size to switch to tasks     */
#define NMIN 50   /* minimum size for final task */
Describe how these variables produce the effect commented above. Experiment with code by changing these variables.

In config.summit.rc is the following line

export KMP_AFFINITY="granularity=thread,scatter"
Explore the documentation for thread affinity to learn more about thread allocation. What is the effect of this variable?

Credits: 15 points for 1 (mandatory), 40 points for 2-4 (bonus).
Due: Thursday, October 5, 5pm.