Welcome to the CITS3402-Project-1 wiki!

Hi Eli, Updates I've made - 
-Command parameters go ./lattice [size] [probability]

-Only print graph is size < 128

-new function that generates new lattice with random bonds

-Updated print graph function to print bond percolation (took a while but it's so pretty), has a third parameter to differentiate printing bond lattice (int 2) and site lattice (int 1) (alternatively we can split into 2 functions but meh).

-In the main function it is running the bond percolation, still need to do fix/implement the cluster size alogrithm and percolation check, i'm running it as depthFirstSearch2.c I've modified it a bit to work with bond percolation but its not implemented yet.

I think a possible way to fix the implementation is to not just mark the visited node but the direction in which the node was visited from, so if you we went on a path south of the current node, we mark the node visited on it's north branch.