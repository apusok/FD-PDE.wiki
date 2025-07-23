# Tutorial 0. Hello world (beginner)

**Hello world** is the most basic program using Message Passing Interface (MPI) or parallel communication. Here we will test our PETSc installation with a `hello_world` test, which will constitute your first code. Detailed description of the test using MPI (can try it out in your spare time): https://mpitutorial.com/tutorials/mpi-hello-world/.

This C application has two files: 
- `Makefile`
- `hello_world.c`, which contains the actual code. 

Later, we will also work with header files ending in `.h`.

**Exercise**: Create a directory `hello_world` and copy the codes below into their respective files. Can do the following from command line:
```
mkdir hello_world
cd hello_world/

touch Makefile
nano Makefile  # copy and paste contents

touch hello_world.c
nano hello_world.c  # copy and paste contents
```

Inspect the file `hello_world.c`. Could you describe the structure of the code and what it does? Each C program has to be compiled before it can execute, and the recipe for compilation is included in `Makefile`. Inspect this file as well.

**Exercise**: Do the following commands and notice what happens/which files are created or deleted in the directory of the code.
- Compile: `make all`
- Clean compilation: `make clean_all`
- Sequential run: `./hello_world`
- Re-compile and run: `mpiexec -n 2 ./hello_world`
- Alternative run (try also with more \#cpus): `mpirun -np 2 ./hello_world`

---
Contents of `Makefile`
```c
CFLAGS	 =
FFLAGS	 =
CPPFLAGS =
FPPFLAGS =
PROG     = hello_world
OBJECTS  = ${PROG}.o

all: ${PROG}
	@echo "# -------------------------------- #"
	@echo "# Compiled Program: " ${PROG} "    #"
	@echo "# -------------------------------- #"
	${RM} ${OBJECTS}

debug: ${PROG}

include ${PETSC_DIR}/lib/petsc/conf/variables
include ${PETSC_DIR}/lib/petsc/conf/rules

${PROG}: ${OBJECTS}
	${RM} ${PROG}
	-${CLINKER} -o ${PROG} ${OBJECTS} ${PETSC_SNES_LIB} ${PETSC_CONTRIB}

clean_all:
	@echo "# -------------------------------- #"
	@echo "#            Full clean            #"
	@echo "# -------------------------------- #"
	@rm -rf ${PROG}
```

Contents of `hello_world.c`
```c
// Static description
static char help[] = "Hello world\n";

// include header files
#include <petsc.h>

// main routine - standard
int main(int argc,char **argv)
{
  // declare variables
  PetscMPIInt  rank, size;
    
  // Initialize
  PetscInitialize(&argc,&argv,(char*)0,help);

  // Get size and rank
  MPI_Comm_size(PETSC_COMM_WORLD,&size);
  MPI_Comm_rank(PETSC_COMM_WORLD,&rank);
    
  // Print message from each rank
  PetscPrintf(PETSC_COMM_SELF,"# My rank is %d out of %d\n",rank,size);

  // Finalize
  PetscFinalize();
}
```

**Back to [Tutorials](./Tutorials)**\
**Back to [HOME](./Home)**
