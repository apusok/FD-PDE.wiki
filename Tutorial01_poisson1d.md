# Tutorial 1. 1-D Poisson equation

Let's build the first FD-PDE model. The Poisson equation is among the most important equations in mathematical physics. It can be written as

```math
\nabla^2\phi = f \tag{1}
```

Here, $\phi$ is an unknown function of space, $f$ is a known function of space, and $\nabla^2$ is the Laplace operator, or Laplacian. In one dimension, the Poisson equation is

$$\frac{\displaystyle \partial^2 \phi}{\displaystyle \partial x^2} = f(x)\tag{2}$$

For various $f(x)$, we can integrate the equation twice, apply boundary conditions and obtain *analytical* solutions. We can also obtain *numerical* solutions; for example, by writing the discrete version of the first derivative of $\phi$ using finite differences as

$$\frac{\displaystyle \partial \phi}{\displaystyle \partial x}\approx
\frac{\phi_{i+1}^n-\phi_i^n}{\Delta x}\tag{3}$$

and the second derivative as

$$\frac{\displaystyle \partial^2 \phi}{\displaystyle \partial x^2}= \frac{\displaystyle \phi_{i+1}^n-2\phi_i^n+\phi_{i-1}^n}{\displaystyle \Delta x^2} = f_i\tag{4}$$

where $\phi_i$ is a discrete value of $\phi$ at $x_i$ location on the grid. The spacing between $x_i$ and $x_{i+1}$ is $\Delta x$.

## Analytical solution
**Exercise**: For the Eq. (1) above with Dirichlet boundary conditions
$\phi(x=0) = 0, \phi(x=1) = 0,$
find an analytical solution for $\phi(x)$ consistent with the boundary conditions and with
$f(x) = \cos(\pi x)$.

## Numerical solution using FD-PDE
Our Poisson equation becomes

$$\frac{\displaystyle \partial^2 \phi}{\displaystyle \partial x^2} = \cos(\pi x)\tag{5}$$

and to solve it we can use the [`FDPDE_ADVDIFF`](./fdpde_advdiff) object for general advection-diffusion conservation laws, which has the form

$${\color{red}{A}}\left(\frac{\partial Q}{\partial t} + \nabla\cdot({\color{red}{\textbf{u}}}Q)\right) - \nabla\cdot\left({\color{red}{B}}\nabla Q\right) +{\color{red}{C}} = 0 \tag{6}$$

where $Q$ is the unknown (i.e., $\phi$), while the coefficients $A$, $B$, $C$, $\textbf{u}$ (velocity) will need to be defined. 

<img src="figs/stencil_advdiff.png" width="70%" />\
Figure 1: FDPDE_ADVDIFF stencil

Eqs. (5) and (6) become equivalent if $\phi\equiv Q$ and
- $A = 0, \textbf{u}=\textbf{0},$
- $B = 1,$
- $C = \cos(\pi x)$.

**Exercise 1**: Verify this is the case. Where are the coefficients $B, C$ and the unknown $\phi$ located on the grid in Figure 1? Why $B$ has multiple components? What value do coefficients $B_z$ take to solve our 1-D problem?

Instead of discretising equations as in Eq. (4), the user will only have to specify the **FD-PDE coefficients and the boundary conditions**. We also know the analytical solution from the previous exercise, so we will use this to do an error convergence test for the Poisson equation (i.e., we know that the convergence rate of numerical solutions to the Poisson equation is second-order).

## Code template
We recommend you work within the `FD-PDE/` directory for these tutorials. Go to `models/` and do the following 
- Create directory: `mkdir poisson_1d`
- Create files:
```
cd poisson_1d/
touch poisson_1d.c
touch Makefile
```
- Copy the contents at the end of this tutorial for both files.
- Try to compile the code with: `make clean_all` and `make all` 
- Compilation will throw errors because the code has `????` that need to be replaced in the exercises below.

## Exercise 2
**Ex 2.1**: Open the files with [Visual Studio Code](https://code.visualstudio.com) (or another editor) and inspect the structure of the code in `poisson_1d.c`. What does the `main()` function do? What other functions are in the code and what do they do? Where are they defined? 

**Ex 2.2**: Modify the function `FormBCList()` with the correct boundary conditions. Hint: 1) use the correct coordinates in the grid, 2) check FD-PDE test examples on how to set boundary conditions. 

**Ex 2.3**: Modify the function `FormCoefficient()` with the correct FD-PDE coefficients determined above.

**Ex 2.4**: Modify the function `ComputeAnalyticalSolution()` with the correct analytical solution for $\phi$ you obtained earlier. 

**Ex 2.5**: Outline the steps to access a PETSc vector (i.e., `Vec x`) into a 2-D array (`PetscScalar ***xx`) in `ComputeErrorNorms()`?

**Ex 2.6**: Compile the code with `make all` --- don't worry, this might be your fist experience producing errors. Correct every error until you have no compilation errors.

**Ex 2.7**: Run code 
- With default parameters: `./poisson_1d` 
- Change the resolution: `./poisson_1d -nx 50 -nz 50` 
- To have more information on solver, memory usage and options, run with the following options (try to keep these flags as default in the future):
`./poisson_1d -nx 50 -nz 50 -log_view -snes_monitor -ksp_monitor`

Inspect the new output; in particular, in the section **Memory usage**, the column of Creations must equal the column of Destructions except for Viewer. Can you think why that might be the case?

**Ex 2.7**: Visualize the numerical and analytical solutions with
```
python
import dmstagoutput as dmout
dmout.general_output_imshow('out_solution',None,'bilinear')
dmout.general_output_imshow('out_analytical_solution',None,'bilinear')
```
You should obtain two .pdf files in the directory.

**Ex 2.8**: Visualise the solution using python/Jupyter notebook. See example how to load data in [Convergence_Poisson_1d.ipynb](jupyter/Convergence_Poisson_1d.ipynb)

## Exercise 3
In this exercise, we will run a convergence test using python. The L1-norm of a vector is defined as 

$$||\textbf{q}||_1 = \sum _{i=0}^{N-1} q_i\tag{7}$$

where $q_i = (\phi_i-\phi_i^{an})\Delta x$, $\phi_i$ are the components of the discrete solution vector, and $\phi_i^{an}$ are the components of the analytical solution evaluated at the same discrete points. The L2-norm of a vector is defined as 

$$||\textbf{q}||_2 = \left(\sum _{i=0}^{N-1} q_i^2\right)^{1/2}\tag{8}$$

We can use these norms to generate error measurements and verify the code. The absolute error of the numerical solution of the same problem is

$$E = \frac{||\phi-\phi^{an}||_2}{||\phi^{an}||_2}\tag{9}$$

**Exercise**: Evaluate the error of your numerical solution as a function of $\Delta x$. Make a plot of $\log_{10}E$ versus $\log_{10}\Delta x$. What is the slope? How does the error scale with the grid spacing, $\Delta x$?

---
Contents of `Makefile`
```c
include ${PETSC_DIR}/lib/petsc/conf/variables
include ${PETSC_DIR}/lib/petsc/conf/rules

FDPDE_DIR = ../../src

PROG = poisson_1d
OBJECTS  = ${PROG}.o

SRC := 	fdpde_snes.c \
	fdpde_dmstag.c \
	fdpde_dmswarm.c \
	fdpde_utils.c \
	fdpde.c \
	fdpde_stokes.c \
	fdpde_stokes_residual.c \
	fdpde_stokesdarcy2field.c \
	fdpde_stokesdarcy2field_residual.c \
	fdpde_stokesdarcy3field.c \
	fdpde_stokesdarcy3field_residual.c \
	fdpde_advdiff_advect.c \
	fdpde_advdiff_residual.c \
	fdpde_advdiff.c \
	fdpde_enthalpy.c \
	fdpde_enthalpy_residual.c \
	fdpde_composite.c \

HDR := 	benchmark_solcx.h \
	benchmark_cornerflow.h \
	fdpde_snes.h \
	fdpde_dmstag.h \
	fdpde_dmswarm.h \
	fdpde_utils.h \
	fdpde.h \
	fdpde_stokes.h \
	fdpde_stokesdarcy2field.h \
	fdpde_stokesdarcy3field.h \
	fdpde_advdiff.h \
	fdpde_enthalpy.h \
	fdpde_composite.h \

FDPDE_SRC = $(patsubst %,${FDPDE_DIR}/%,${SRC})
FDPDE_HDR = $(patsubst %,${FDPDE_DIR}/%,${HDR})

FDPDE_OBJ := $(patsubst %.c,%.o,${FDPDE_SRC})

all: ${PROG}
	@echo "# -------------------------------- #"
	@echo "# Compiled Program: " ${PROG} "    #"
	@echo "# -------------------------------- #"
	${RM} ${OBJECTS} $(FDPDE_OBJ)

%.o: %.c $(FDPDE_HDR)
	-$(PCC) $(CFLAGS) -O2 -o $@ -c $< $(PETSC_CC_INCLUDES)

${PROG}: ${OBJECTS} $(FDPDE_OBJ)
	${RM} ${PROG}
	-${CLINKER} -o ${PROG} ${OBJECTS} ${FDPDE_OBJ} ${PETSC_SNES_LIB} ${PETSC_CONTRIB}

clean_all:
	@echo "# -------------------------------- #"
	@echo "#            Full clean            #"
	@echo "# -------------------------------- #"
	@rm -rf ${PROG}
```

Contents of `poisson_1d.c`
```c
static char help[] = "Application to solve an 1D Poisson equation FDPDE_ADVDIFF \n\n";

#include "../../src/fdpde_advdiff.h"

#define COEFF_ELEMENT_A   0
#define COEFF_ELEMENT_C   1
#define COEFF_FACE_B      0
#define COEFF_FACE_u      1

// ---------------------------------------
// Function definitions
// ---------------------------------------
PetscErrorCode ComputeAnalyticalSolution(DM,Vec*);
PetscErrorCode ComputeErrorNorms(DM,Vec,Vec);
PetscErrorCode FormCoefficient(FDPDE,DM,Vec,DM,Vec,void*);
PetscErrorCode FormBCList(DM,Vec,DMStagBCList,void*);

// ---------------------------------------
// MAIN
// ---------------------------------------
#undef __FUNCT__
#define __FUNCT__ "main"
int main (int argc,char **argv)
{
  FDPDE           fd;
  PetscInt        nx, nz;
  PetscScalar     L, H;
  DM              dm;
  Vec             x, x_analytical;
  MPI_Comm        comm;
  PetscLogDouble  start_time, end_time;
  char            fname[PETSC_MAX_PATH_LEN] = "out_solution";
  char            fdir[PETSC_MAX_PATH_LEN] = ".";
  char            fout[PETSC_MAX_PATH_LEN];
    
  // Initialize application
  PetscCall(PetscInitialize(&argc,&argv,(char*)0,help));
  PetscCall(PetscTime(&start_time)); 

  comm = PETSC_COMM_WORLD;
  nx   = 10;
  nz   = 10;
  L    = 1.0;
  H    = 1.0;

  // Read options from command line
  PetscCall(PetscOptionsGetInt(NULL, NULL, "-nx", &nx, NULL)); 
  PetscCall(PetscOptionsGetInt(NULL, NULL, "-nz", &nz, NULL)); 
  PetscCall(PetscOptionsGetScalar(NULL, NULL, "-L", &L, NULL)); 
  PetscCall(PetscOptionsGetScalar(NULL, NULL, "-H", &H, NULL)); 
  PetscCall(PetscOptionsGetString(NULL,NULL,"-fname",fname,sizeof(fname),NULL)); 
  PetscCall(PetscOptionsGetString(NULL,NULL,"-fdir",fdir,sizeof(fdir),NULL)); 

  PetscCall(PetscOptionsInsert(PETSC_NULLPTR,&argc,&argv,NULL)); 

  // Create the FD-PDE object
  PetscCall(FDPDECreate(comm,nx,nz,0.0,L,0.0,H,FDPDE_ADVDIFF,&fd));
  PetscCall(FDPDESetUp(fd));
  
  // Set-up advection and time-stepping - NONE in this case
  PetscCall(FDPDEAdvDiffSetAdvectSchemeType(fd,ADV_NONE));
  PetscCall(FDPDEAdvDiffSetTimeStepSchemeType(fd,TS_NONE));

  // Set coefficient and BC evaluation function
  PetscCall(FDPDESetFunctionBCList(fd,FormBCList,NULL,NULL)); 
  PetscCall(FDPDESetFunctionCoefficient(fd,FormCoefficient,NULL,NULL)); 

  // Solve numerical solution
  PetscCall(FDPDESolve(fd,NULL));
  PetscCall(FDPDEGetSolution(fd,&x));
    
  // Compute analytical solution
  PetscCall(FDPDEGetDM(fd, &dm)); 
  PetscCall(ComputeAnalyticalSolution(dm, &x_analytical));

  // Output numerical and analytical solution
  PetscCall(PetscSNPrintf(fout,sizeof(fout),"%s/%s",fdir,fname));
  PetscCall(DMStagViewBinaryPython(dm,x,fout));

  PetscCall(PetscSNPrintf(fout,sizeof(fout),"%s/%s",fdir,"out_analytical_solution"));
  PetscCall(DMStagViewBinaryPython(dm,x_analytical,fout));

  // Compute error norms
  PetscCall(ComputeErrorNorms(dm,x,x_analytical));

  // Destroy objects
  PetscCall(DMDestroy(&dm)); 
  PetscCall(VecDestroy(&x)); 
  PetscCall(VecDestroy(&x_analytical)); 
  PetscCall(FDPDEDestroy(&fd));

  // Time profiling
  PetscCall(PetscTime(&end_time)); 
  PetscPrintf(PETSC_COMM_WORLD,"# Total runtime: %g (sec) \n", end_time - start_time);
  PetscPrintf(PETSC_COMM_WORLD,"# --------------------------------------- #\n");
  
  // Finalize main
  PetscCall(PetscFinalize());
  return 0;
}

// ---------------------------------------
// FormBCList
// ---------------------------------------
#undef __FUNCT__
#define __FUNCT__ "FormBCList"
PetscErrorCode FormBCList(DM dm, Vec x, DMStagBCList bclist, void *ctx)
{
  PetscInt    k,n_bc,*idx_bc;
  PetscScalar *value_bc,*x_bc;
  BCType      *type_bc;
  PetscFunctionBeginUser;
  
  // Left
  PetscCall(DMStagBCListGetValues(bclist,'w','o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));
  for (k=0; k<n_bc; k++) {
    value_bc[k] = ????
    type_bc[k] = BC_DIRICHLET_STAG;
  }
  PetscCall(DMStagBCListInsertValues(bclist,'o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));
  
  // RIGHT
  PetscCall(DMStagBCListGetValues(bclist,'e','o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));
  for (k=0; k<n_bc; k++) {
    value_bc[k] = ????
    type_bc[k] = BC_DIRICHLET_STAG;
  }
  PetscCall(DMStagBCListInsertValues(bclist,'o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));

  // DOWN
  PetscCall(DMStagBCListGetValues(bclist,'s','o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));
  for (k=0; k<n_bc; k++) {
    value_bc[k] = ????
    type_bc[k] = BC_DIRICHLET_STAG;
  }
  PetscCall(DMStagBCListInsertValues(bclist,'o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));

  // UP
  PetscCall(DMStagBCListGetValues(bclist,'n','o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));
  for (k=0; k<n_bc; k++) {
    value_bc[k] = ????
    type_bc[k] = BC_DIRICHLET_STAG;
  }
  PetscCall(DMStagBCListInsertValues(bclist,'o',0,&n_bc,&idx_bc,NULL,&x_bc,&value_bc,&type_bc));
 
  PetscFunctionReturn(PETSC_SUCCESS);
}

// ---------------------------------------
// FormCoefficient
// ---------------------------------------
#undef __FUNCT__
#define __FUNCT__ "FormCoefficient"
PetscErrorCode FormCoefficient(FDPDE fd, DM dm, Vec x, DM dmcoeff, Vec coeff, void *ctx)
{
  PetscInt       i, j, sx, sz, nx, nz;
  Vec            coefflocal;
  PetscScalar    ***c,**coordx,**coordz;
  PetscInt       iprev, inext, icenter;
  PetscInt       iA, iC, iB[4], iu[4];
  PetscFunctionBeginUser;

  // Get domain corners
  PetscCall(DMStagGetCorners(dmcoeff, &sx, &sz, NULL, &nx, &nz, NULL, NULL, NULL, NULL)); 

  // Create coefficient local vector
  PetscCall(DMCreateLocalVector(dmcoeff, &coefflocal)); 
  PetscCall(DMStagVecGetArray(dmcoeff, coefflocal, &c)); 
  
  PetscCall(DMStagGetProductCoordinateArraysRead(dmcoeff,&coordx,&coordz,NULL));
  PetscCall(DMStagGetProductCoordinateLocationSlot(dmcoeff,DMSTAG_LEFT,&iprev));
  PetscCall(DMStagGetProductCoordinateLocationSlot(dmcoeff,DMSTAG_RIGHT,&inext));
  PetscCall(DMStagGetProductCoordinateLocationSlot(dmcoeff,DMSTAG_ELEMENT,&icenter));
    
  // Get locations in the stencil
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_ELEMENT,COEFF_ELEMENT_A, &iA)); 
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_ELEMENT,COEFF_ELEMENT_C, &iC)); 
    
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_LEFT, COEFF_FACE_B,&iB[0]));
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_RIGHT,COEFF_FACE_B,&iB[1]));
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_DOWN, COEFF_FACE_B,&iB[2]));
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_UP,   COEFF_FACE_B,&iB[3]));

  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_LEFT, COEFF_FACE_u,&iu[0]));
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_RIGHT,COEFF_FACE_u,&iu[1]));
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_DOWN, COEFF_FACE_u,&iu[2]));
  PetscCall(DMStagGetLocationSlot(dmcoeff,DMSTAG_UP,   COEFF_FACE_u,&iu[3]));
  
  // Loop over local domain
  for (j = sz; j < sz+nz; j++) {
    for (i = sx; i <sx+nx; i++) {
      PetscInt  ii;

      { // A = 0.0
        c[j][i][iA] = 0.0;
      }

      { // C = cos(pi*x)
        c[j][i][iC] = ????
      }

      { // B = 1.0, Bz = 0
        for (ii = 0; ii < 4; ii++) {
          c[j][i][iB[ii]] = ????
        }
      }

      { // u = 0 (edge)
        for (ii = 0; ii < 4; ii++) {
          c[j][i][iu[ii]] = 0.0;
        }
      }
    }
  }

  // Restore arrays, local vectors
  PetscCall(DMStagRestoreProductCoordinateArraysRead(dmcoeff,&coordx,&coordz,NULL));
  PetscCall(DMStagVecRestoreArray(dmcoeff,coefflocal,&c));
  PetscCall(DMLocalToGlobalBegin(dmcoeff,coefflocal,INSERT_VALUES,coeff)); 
  PetscCall(DMLocalToGlobalEnd  (dmcoeff,coefflocal,INSERT_VALUES,coeff)); 
  
  PetscCall(VecDestroy(&coefflocal)); 

  PetscFunctionReturn(PETSC_SUCCESS);
}

// ---------------------------------------
// Compute analytical solution
// ---------------------------------------
PetscErrorCode ComputeAnalyticalSolution(DM dm,Vec *_x_analytical)
{
  PetscInt       i, j, sx, sz, nx, nz, Nx, Nz, idx, icenter;
  PetscScalar    ***xx_analytical;
  PetscScalar    **coordx,**coordz;
  Vec            x_analytical, x_analytical_local;
  PetscFunctionBeginUser;

  // Create local and global vectors for analytical solution
  PetscCall(DMCreateGlobalVector(dm,&x_analytical)); 
  PetscCall(DMCreateLocalVector (dm,&x_analytical_local)); 
  PetscCall(DMStagVecGetArray(dm,x_analytical_local,&xx_analytical)); 

  // Get domain corners
  PetscCall(DMStagGetGlobalSizes(dm, &Nx, &Nz,NULL));
  PetscCall(DMStagGetCorners(dm, &sx, &sz, NULL, &nx, &nz, NULL, NULL, NULL, NULL)); 
  
  // Get dm coordinates array
  PetscCall(DMStagGetProductCoordinateArraysRead(dm,&coordx,&coordz,NULL));
  PetscCall(DMStagGetProductCoordinateLocationSlot(dm,DMSTAG_ELEMENT,&icenter));

  // Get location in stencil
  PetscCall(DMStagGetLocationSlot(dm,DMSTAG_ELEMENT,0, &idx)); 

  // Loop over local domain
  for (j = sz; j < sz+nz; j++) {
    for (i = sx; i <sx+nx; i++) {
        xx_analytical[j][i][idx] = ????
    }
  }

  // Restore arrays
  PetscCall(DMStagRestoreProductCoordinateArraysRead(dm,&coordx,&coordz,NULL));

  // Restore and map local to global
  PetscCall(DMStagVecRestoreArray(dm,x_analytical_local,&xx_analytical)); 
  PetscCall(DMLocalToGlobalBegin(dm,x_analytical_local,INSERT_VALUES,x_analytical)); 
  PetscCall(DMLocalToGlobalEnd  (dm,x_analytical_local,INSERT_VALUES,x_analytical)); 
  PetscCall(VecDestroy(&x_analytical_local)); 

  // Assign pointers
  *_x_analytical  = x_analytical;
  
  PetscFunctionReturn(PETSC_SUCCESS);
}

// ---------------------------------------
// ComputeErrorNorms
// ---------------------------------------
PetscErrorCode ComputeErrorNorms(DM dm,Vec x,Vec x_analytical)
{
  PetscInt       i, j, sx, sz, nx, nz, Nx, Nz, idx;
  PetscScalar    ***xx, ***xa;
  PetscScalar    dx, dz, dv, nrm, nrm_an, gnrm, gnrm_an, L1nrm, L1gnrm, E;
  Vec            xlocal, xalocal;
  MPI_Comm       comm;
  PetscFunctionBeginUser;

  comm = PETSC_COMM_WORLD;

  // Get domain corners
  PetscCall(DMStagGetGlobalSizes(dm, &Nx, &Nz,NULL));
  PetscCall(DMStagGetCorners(dm, &sx, &sz, NULL, &nx, &nz, NULL, NULL, NULL, NULL)); 

  // Map global vectors to local domain
  PetscCall(DMGetLocalVector(dm, &xlocal)); 
  PetscCall(DMGlobalToLocal (dm, x, INSERT_VALUES, xlocal)); 
  PetscCall(DMStagVecGetArray(dm,xlocal,&xx)); 

  PetscCall(DMGetLocalVector(dm, &xalocal)); 
  PetscCall(DMGlobalToLocal (dm, x_analytical, INSERT_VALUES, xalocal)); 
  PetscCall(DMStagVecGetArray(dm,xalocal,&xa)); 

  // Get location in stencil
  PetscCall(DMStagGetLocationSlot(dm,DMSTAG_ELEMENT,0, &idx)); 

  // Initialize norms
  nrm    = 0.0;
  nrm_an = 0.0;
  L1nrm  = 0.0;
  dx     = 1.0/Nx;
  dz     = 1.0/Nz;
  dv     = dx*dz;

  // Loop over local domain
  // j = (int)Nx*0.5;
  for (j = sz; j < sz+nz; j++) {
    for (i = sx; i <sx+nx; i++) {
      PetscScalar diff;

      // Calculate L2 norm
      diff = xx[j][i][idx]-xa[j][i][idx];
      nrm    += diff*diff*dv;
      nrm_an += xa[j][i][idx]*xa[j][i][idx]*dv;

      // Calculate L1 norm
      L1nrm += PetscAbsScalar(diff)*dv;
    }
}

  // Collect data
  PetscCall(MPI_Allreduce(&nrm, &gnrm, 1, MPI_DOUBLE, MPI_SUM, comm)); 
  PetscCall(MPI_Allreduce(&nrm_an, &gnrm_an, 1, MPI_DOUBLE, MPI_SUM, comm)); 
  PetscCall(MPI_Allreduce(&L1nrm, &L1gnrm, 1, MPI_DOUBLE, MPI_SUM, comm)); 
  
  // L2 error norm
  E = PetscSqrtScalar(gnrm/gnrm_an);

  // Restore arrays and vectors
  PetscCall(DMStagVecRestoreArray(dm,xlocal,&xx)); 
  PetscCall(DMRestoreLocalVector(dm,&xlocal)); 

  PetscCall(DMStagVecRestoreArray(dm,xalocal,&xa)); 
  PetscCall(DMRestoreLocalVector(dm,&xalocal)); 

  // Print information
  PetscPrintf(comm,"# NORMS: \n");
  PetscPrintf(comm,"# Solution: norm1 = %1.12e\n",L1gnrm);
  PetscPrintf(comm,"# Solution: norm2 = %1.12e\n",E);
  PetscPrintf(comm,"# Grid info: hx = %1.12e N = %d \n",dx, Nx);

  PetscFunctionReturn(PETSC_SUCCESS);
}
```

**Back to [Tutorials](./Tutorials)**\
**Back to [HOME](./Home)**
