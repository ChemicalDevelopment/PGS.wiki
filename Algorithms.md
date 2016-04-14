# Notes
Big-O notation is assuming the actual number inputted, **not** the bit-length.

# Prime verification

## Sieve Function
Instead of testing primality for every single evaluation (which would be costly!) We generate a list of whether the index is prime, and then check the nth in the array to see if it is prime. Much faster, but has a lot of overhead. Has O(NloglogN)


# Search
## Quadratics
Looking for all coefficients >= -c and < c takes complexity O(S(C(M^2 + M + 1) + C^3)) where S is our sieve complexity, and M is the maximum x input we are to evaluate at, so a general search has O(CM^2loglogCM^2 + C^3)
