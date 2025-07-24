# Tutorial 3. 2-D Time-dependent diffusion equation

The temperature diffusion equation is given by 

$$\rho c_p\frac{\partial T}{\partial t}-\nabla\cdot(k\nabla T) = f\tag{1}$$

where $\rho$ is density, $c_p$ is heat capacity, $k$ is conductivity, $T$ is temperature, and $f$ is a source term.

In this tutorial, we will extend the problem in [Tutorial 2](./Tutorial02_poisson2d_mms.tex) to include the time derivative (i.e., time discretisation and a time loop). First modify the following to set the time-stepping and advection schemes
```
FDPDEEnthalpySetTimeStepSchemeType(fd,TS_CRANK_NICHOLSON);
FDPDEEnthalpySetAdvectSchemeType(fd,ADV_FROMM);
```
Crank-Nicholson is a semi-implicit time-stepping scheme that is second-order accurate, and Fromm is a second order advection scheme.

Then modify the snippet below to include a time loop in your code
```c
istep = 0;
// Time loop
while (istep <= nstep) {
  FDPDESolve(fd,NULL);
  FDPDEGetSolution(fd,&x);
  -> copy solution to old_solution
  -> calculate MMS solution at t(istep)
  -> calculate error norms at t(istep)
  -> output solution
}
```

## Exercises
Hint: Use the code in [Tutorial 2](./Tutorial02_poisson2d_mms.tex) as a starting base for this tutorial.

**Ex 1.1**: Write a SymPy script and design synthetic (MMS) functions to $\rho, c_p, k, T$ and calculate $f$. Note that there are 3 basic variables now $t, x, z$.

**Ex 1.2**: What are the `FDPDE_ADVDIFF` coefficients for this problem?

**Ex 1.3**: Create a new FD-PDE application called `diffusion_2d_MMS`. Implement this new problem. You will have to specify a time-stepping scheme and implement the parameters needed for time-stepping. Use some of the examples in `tests/`.

**Ex 1.4**: Perform a spatial error convergence test: keep $\Delta t$ constant and vary $N$ (number of cells $n_x=n_z=N$). Analyze the error at same end time $t_\text{max}=Nt*\Delta t$. What is the slope when you plot $\log_{10}E$ versus $\log_{10}\Delta x$?

**Ex 1.5**: Perform a temporal error convergence test: keep $\Delta x, t_\text{max}$ constant and vary $Nt$. Analyze the error at same end time $t_\text{max}$. What is the slope when you plot $\log_{10}E$ versus $\log_{10}\Delta t$?


**Back to [Tutorials](./Tutorials)**\
**Back to [HOME](./Home)**
