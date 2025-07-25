# Tutorial 3. 2-D Time-dependent diffusion equation

The temperature diffusion equation is given by 

$$\rho c_p\frac{\partial T}{\partial t}-\nabla\cdot(k\nabla T) = f\tag{1}$$

where $\rho$ is density, $c_p$ is heat capacity, $k$ is conductivity, $T$ is temperature, and $f$ is a source term. In addition to the boundary conditions, solving Eq. (1) will require specifying initial conditions too. 

In this tutorial, we will extend the problem in [Tutorial 2](./Tutorial02_poisson2d_mms) to include the time derivative (i.e., time discretisation and a time loop). Use the following tests `test_advdiff_advtime.c` and `test_advdiff_mms_convergence.c` as reference examples.

## Exercises

**Ex 1.1**: Divide the equation by $\rho c_p$ such that you have 
$$\frac{\partial T}{\partial t}-\nabla\cdot(\kappa\nabla T) = F\tag{2}$$

where $\kappa = k/\rho c_p$ would be diffusivity and $F=f/\rho c_p$ is the source term. We can also assume Eq. (2) has been scaled, such that $T\in [-1,1]$ and only 2 coefficients need to be given MMS functions. What are the `FDPDE_ADVDIFF` coefficients for this problem?

**Ex 1.2**: Write a SymPy script and design synthetic (MMS) functions to $\kappa, T$ and calculate $F$. Note that there are 3 basic variables now $t, x, z$. 

**Ex 1.3**: Create a new FD-PDE application called `diffusion_2d_MMS`, based on [Tutorial 2](./Tutorial02_poisson2d_mms), change the names and compile.

- Update the MMS functions in the .c code, and add a dummy variable `t` for now.
- We need some variables to discretize time: `dt, t, nt, istep`. Declare these variable and add user input commands for
```c
  PetscInt        nt, istep;
  PetscScalar     t, dt;

  PetscCall(PetscOptionsGetInt(NULL, NULL, "-nt", &nt, NULL));
  PetscCall(PetscOptionsGetScalar(NULL, NULL, "-dt", &dt, NULL));  
```
Also it is good practice to initialize all parameters with default values
```c
t  = 0.0;
dt = 1e-2;
nt = 1;
```
- Next, change the time-stepping and advection schemes
```c
FDPDEEnthalpySetTimeStepSchemeType(fd,TS_CRANK_NICHOLSON);
FDPDEEnthalpySetAdvectSchemeType(fd,ADV_FROMM);

// Set timestep
PetscCall(FDPDEAdvDiffSetTimestep(fd,dt));
```
Crank-Nicholson is a semi-implicit time-stepping scheme that is second-order accurate, and Fromm is a second order advection scheme.

- Then modify the snippet below to include a time loop in your code (see `test_advdiff_advtime.c` for example)
```c
istep = 1;
// Initial conditions
<>

// Time loop
while (istep <= nt) {
  // calculate numerical solution at t
  FDPDESolve(fd,NULL);
  FDPDEGetSolution(fd,&x);

  // copy solution to previous timesteps
  <>

  // calculate MMS solution at t
  // calculate error norms at t
  // output solution

  // clean-up

  // update time
  t += dt;
}
```
<> will need to be replaced with functions in the next steps. For now, make sure the syntax is correct for what is inside.
1) Which objects are created inside the while loop? Make sure you destroy them also inside the loop.
2) Modify the output filenames such that they include the time step. For example,
```c
PetscCall(PetscSNPrintf(fout,sizeof(fout),"%s/%s_%d",fdir,"out_analytical_solution",istep));
``` 
- Next we will create a User context to store variables and structures. This is also needed for `FormCoefficient()` and `FormBCList()` and can be passed anywhere in the code. Add the following in the header
```c
// User context
typedef struct {
  PetscScalar  t;
} UsrData;
```
In the `main()` define a UsrData variable with
```c
UsrData         *usr;
```
Then allocate memory to usr immediately after `PetscInitialize()` 
```c
// Allocate memory to application context
PetscCall(PetscMalloc1(1, &usr)); 
```
and destroy before `PetscFinalize()` with
```c
PetscCall(PetscFree(usr));
```
To pass the usr context to `FormBClist()` do the following
1) Inside the function declare
```c
UsrData     *usr = (UsrData*)ctx;
```
2) Modify the function handler
```c
PetscCall(FDPDESetFunctionBCList(fd,FormBCList,NULL,usr)); 
```

Do the exact same steps for `FormCoefficient()`.

- Eq. (2) requires setting initial conditions for $T$ at $t=0$. Use the following template and create a function `SetInitialProfile()`:
```c
  // Initial conditions
  PetscCall(FDPDEAdvDiffGetPrevSolution(fd,&xprev));
  //PetscCall(SetInitialProfile(dm,xprev,usr->t));
  PetscCall(VecDestroy(&xprev));

  PetscCall(FDPDEGetCoefficient(fd,&dmcoeff,NULL));
  PetscCall(FDPDEAdvDiffGetPrevCoefficient(fd,&xcoeffprev));
  PetscCall(FormCoefficient(fd,dm,xprev,dmcoeff,xcoeffprev,usr));
  PetscCall(VecDestroy(&xcoeffprev));

```
`SetInitialProfile()` should be similar to `ComputeAnalyticalSolution()`. Notice how we reuse `FormCoefficient()` to initialize `xcoeffprev`.

- Copy solution to previous timestep in the time loop just before updating `t`
```c
// Copy solution to previous solution
PetscCall(FDPDEAdvDiffGetPrevSolution(fd,&xprev));
PetscCall(VecCopy(x,xprev));
PetscCall(VecDestroy(&xprev));

PetscCall(FDPDEGetCoefficient(fd,&dmcoeff,&coeff));
PetscCall(FDPDEAdvDiffGetPrevCoefficient(fd,&coeffprev));
PetscCall(VecCopy(coeff,coeffprev));
PetscCall(VecDestroy(&coeffprev));
```

- Fix compilation errors. First, run with
```
./diffusion_2d -nt 0 -log_view
```
to avoid the time loop, check initial conditions and whether memory allocation was done correctly in the code. Output `xprev` and `xcoeffprev` in the initial conditions are visualise the fields with python (i.e., using dmstagoutput). Make sure the FD-PDE coefficients are correct.

Then run for 1 timestep
```
./diffusion_2d -nt 1 -log_view -snes_monitor -ksp_monitor
```
and check again the output and whether memory allocation was done correctly in the code. If everything looks good, you can run a longer time loop and higher resolution and investigate the output.
```
./diffusion_2d -nt 10 -nx 50 -nz 50 -log_view -snes_monitor -ksp_monitor
```
For the next steps you might want to output only the last time step with 
```
if (istep % nt == 0 ) {
}
```

**Ex 1.4**: Perform a spatial error convergence test: keep $\Delta t$ constant and vary $N$ (number of cells $n_x=n_z=N$). Analyze the error at same end time $t_\text{max}=Nt*\Delta t$ in similar way as in [Tutorial 2](./Tutorial02_poisson2d_mms). What is the slope when you plot $\log_{10}E$ versus $\log_{10}\Delta x$?

**Ex 1.5**: Perform a temporal error convergence test: keep $\Delta x, t_\text{max}$ constant and vary $Nt$. Analyze the error at same end time $t_\text{max}$. What is the slope when you plot $\log_{10}E$ versus $\log_{10}\Delta t$?

The spatial-temporal errors (L2-norm in time and space) are defined as in Eq. 2.5.8 on page 23 in [FD-PDE Benchmarks](https://drive.google.com/file/d/1eMRSPnwmhr6tx4p1jTDj8rqTavWykSwH/view?usp=sharing).


**Back to [Tutorials](./Tutorials)**\
**Back to [HOME](./Home)**
