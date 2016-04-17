# DISCLAIMER
Bash scripting with workloads is now obsolete. You should now start using PGSGUI project / jar to use custom workloads and clspecs. See the wiki on PGSGUI for that. Everything on this page should work, but no new features will be added.


# Scripting
This is a basic guide to scripting bash workloads.

## Custom Workloads
By default, I give you a custom workload file:
```
#!/bin/bash

#This should be the JPGS jar file
JAR_FILE="/home/cade/projects/PGS/releases/JPGS/JPGS.jar"
#Change this to whatever workload you want
WORK_LOAD="/home/cade/projects/PGS/scripts/workloads/brute100"
#These are the specifications of the CL device you'd like
CL_SPECS="/home/cade/projects/PGS/scripts/clspecs/CPU"

java -jar $JAR_FILE $WORK_LOAD $CL_SPECS
```

You can see what's going on here, but here is the workloads file:
```
-100 #This is where we start for the x^2 coefficient
200 #How many more do we go up
-100 #The x coefficient
200 #How long do we go
-100 #The constant coefficient start
200 #How long do we go
40 #Notable prime
40 #Notable distinct primes
10 #work_a
10 #work_b
10 #work_c
QUADRATIC #Kernel enums start here
ABS #Absolute value
CONSECUTIVE #Care about consecutive
DISTINCT #Care about distinct
INT32 #Only use 32 bit integers
```

Mostly self explanatory. You can add a comment in a workload file by putting a space after the flag
The work_ params have to do with scaling OpenCL devices. Please see the other pages in the wiki for optimizations.
The kernel enums can be of variable length, you could leave off INT32, and it wouldn't mess you up.
I haven't added support for all the optimized kernels yet, so these don't do anything at the moment.

The first 6 params have to do with where do I start
(start the process at -100x^2 + bx + c and go for 200 more, that is to 100x^2 + bx + c)

And you supply two arguments, the workload and clspecs. We'll go over clspecs in the next section.

## Custom clspecs
By default, an empty text file (not a null one!) will work for clspecs. It, if supplied with no arguments, looks for the best (in it's opinion) specs to use.
It's a number of flags from: http://nativelibs4java.sourceforge.net/javacl/api/1.0.0-RC4/com/nativelibs4java/opencl/CLPlatform.DeviceFeature.html
Type them in (case sensitive!) and it will try to find one that meets all the criteria

By doing this, you can request a CPU, GPU, or other specs to use