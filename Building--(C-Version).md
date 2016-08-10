This page is for building the `C` version of the repo. For the full Java Portion, check out the other page $todo.

# Simple
```
git clone https://github.com/ChemicalDevelopment/PGS.git
cd PGS/C
make
cd exec_files
chmod +x brute_1000.sh
./brute_1000.sh
```
You can make your own bash files to run as well. The basic format is:
```../PGS.out 0 0 $sieve $p0m $p0n $p1m $p1n $p2m $p2n```
$sieve is max prime it sieves to (should be more than the max polynomial value)
p0m is min 1st term in the quadratic (the `a` in ax^2 + bx + c), and p0n is the length. So if p0m = 10 and p0n = 100, the program tests a = 10 ... 100+10
p1m and p1n are the same as above, but with `b` term
p2m and p2n are the `c` term.