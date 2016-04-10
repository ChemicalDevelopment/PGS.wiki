# Notes
Big-O notation is assuming the actual number inputted, **not** the bit-length.

# Prime verification

## Init function
For larger computations, it is often worth using isprime() instead of the lower level functions. To do this, you need to call init(). This calls a sieve that computes the first 2 ^ PRIMETEST_EXP and stores them in a sorted array for later. This uses O(N) memory, and O(NloglogN) time. A one-time-only computation. We store a smaller array with the first 2^SHORT_BS_CUTOFF_EXP primes, for an optimized sorting algorithm.

## Small Primes
In PGSlib.h, if a number tested by isprime is less than DIV_CUTOFF, the program trial divides the number to see if it is prime. This has complexity O(sqrt(N)), but with little memory overhead, so this is a fast way for small numbers. By default, DIV_CUTOFF is 100

## Medium Primes
In PGSlib.h if the number tested is less than 2^SHORT_BS_CUTOFF_EXP, we run an altered binary search on our small list, which is SHORT_BS_CUTOFF_EXP / PRIMETEST_EXP as fast as the larger array. It is a default binary search, and has a complexity of O(SHORT_BS_CUTOFF_EXP), assuming random access memory.

## Large Primes
For primes larger than the other two methods, we binary search the largest Array of primes for our prime, and if it is in there, we know it's prime. Has O(PRIMETEST_EXP) upper bounds.

# Search
## General Search
We are looping up to C for each coefficient, maxing out at M x values, and we must have an upper bound for our sieve at C(M^2 + M + 1), the search has complexity O(log(C)C^3+log(M)). 