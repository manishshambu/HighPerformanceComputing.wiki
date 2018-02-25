Midterm Exam
October 19, 2017
Due date: November 7, 9:30am (paper or email)

Credits: 200 points

Resources: You have to work on this exam individually. You are free to refer to the lecture notes and only the resources listed on class web page. You can also consult general sequential algorithm books such as Cormen. However, you are not to consult other online resources.

If an algorithm that we discussed in class is directly applicable, you can use it and just mention its name. If it needs any modification, you should describe the required modifications in detail.

Evaluation: I may ask you to present and analyze any or some of the questions in person.

A kD mesh network is created by connecting corresponding nodes in a (k−1)D mesh linearly. Linear, 2D, and 3D mesh networks that we saw in class are sub-categories of kD mesh network. Assuming there are q>1 processors in each dimension, there are p=qk processors in the kD mesh network.

What is the network’s diameter, bisection width, arc connectivity, and cost. All expressions should only include k, q, and p. For each case, briefly explain how you reached that expression.

Give an algorithm for all-to-all broadcast on a kD mesh. Express the communication cost as a function of latency ts, bandwidth tw, q, k, and message size m.

What is the algorithm and communication cost for all-to-all reduce on a kD mesh?

What other network that we saw in class is a sub-category of kD mesh? Explain.

The Floyd–Warshall algorithm is for finding all-pairs shortest paths in a graph. Our objective is to extend Floyd-Warshall’s algorithm for parallel execution on p processors. The input is the adjacency matrix A and the output is the shortest distance matrix D.

Express the communication pattern on 1D row blocking, 1D column blocking and 2D blocking of matrices A and D.

For each algorithm above, express the parallel run time, speedup, efficiency, and iso-efficiency functions.

Let A be an array of n elements together with a label matrix L of the same size such that li∈{1,…,k}. Each element li in L is the label for element ai. The number of labels k is a constant. Propose an O(logn) time EREW PRAM algorithm that stably reorders the elements of A based on their label such that after reordering:

All elements with label m are before any element with label n>m.
If elements ai and aj have the same label and j>i, ai is located before aj (i.e., preserving their relative order from A).
Let A be an n×n lower triangular matrix such that n=2k. Assume that A is non-singular. Partition the matrix into four blocks, each of size n2×n2 as

A=[A11A210A22].

Show that the inverse of A is given by
A−1=[A−111−A−122A21A−1110A−122].

Develop a divide and conquer algorithm on PRAM to compute A−1 in O(log2n) time. Explain why the algorithm depth is O(log2n). What is the total work?
Let A be an array of size n=2k consisting of two sorted sub-sequences such that Al=(a0,…,an/2−1) and Au=(an/2,…,an−1) each are sorted. The odd-even merge is defined as following

def odd_even_merge(A):
    #All operations are in-place

    n = A.size
    if (n>2):
        odd_even_merge(A[0:n:2]) #even sub-sequences
        odd_even_merge(A[1:n:2]) #odd  sub-sequences

        for i in range(1,n-1,2):
            #compare elements with given indices in A
            #and swaps in place
            compare_swap(A,i,i+1)
    else:
        compare_swap(A,0,1)
It can be shown that the returned array is sorted (you are not required to do so).

Assuming that this claim is true, explain how you can extend this merge algorithm to a sort algorithm (i.e., odd-even merge sort).

Draw the sorting network for the odd-even merge sort you proposed for n=16. State the network’s depth and size for general n.