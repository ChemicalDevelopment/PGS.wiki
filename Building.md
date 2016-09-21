PGS is platform neutral.

To build your own version, assure that you have `gcc`, and a version of node.

I have included in the base directory `run_c.sh` and `run_jcl.sh`.

For opencl (jcl), you need to install it, which may be frustrating. For advanced users only.

OpenCL is only useful if you have a nice dedicated GPU, or if you have a multi-CPU or SLI setup.

Unfortunately, you will have to install from different sources depending on your setup. I would just search `OpenCL AMD install` or `OpenCL Intel Install` depending on your manufacturer. This version is not tested very much, and will probably contain bugs.