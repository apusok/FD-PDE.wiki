# Tutorial 2. 2-D Poisson equation using the Method of Manufactured Solutions (MMS)

The MMS provides a general procedure for creating an analytical solution for code verification (i.e., *Fundamentals of
Verification and Validation*, Roache, 1998). The idea behind is to manufacture an exact solution and/or coefficients, without being concerned about their physical meaning. The strengths of MMS is to verify that the code is producing discrete solutions of the quality expected by that particular numerical method. Thus, MMS can be applied to arbitrarily complex PDEs (linear, non-linear, time dependent) and to arbitrarily complex domains and boundary conditions.

**Some restrictions:** The MMS functions must be smooth and differentiable, without singularities. The coefficients must also be chosen such that are physically reasonable (i.e., $k$ or coefficients representing viscosity should not be negative).

## MMS functions
Let's modify slightly the Poisson equation in [Tutorial 1](./Tutorial01_poisson1d.tex) such that it becomes the steady-state temperature diffusion equation

$$\nabla\cdot(k\nabla T) = f\tag{1}$$

where $k$ is conductivity, $T$ is temperature, and $f$ is a source term.

The method of manufactured solutions works in the following way
1. Assign synthetic (MMS) functions to $k, T$ and calculate $f$ such that Equation~\eqref{eq:diffT} is satisfied. For example,

$$k_\text{MMS} = k_0+\sin(2\pi x)\sin(2\pi z) \tag{2}$$

$$T_\text{MMS} = \cos(2\pi x)\sin(2 \pi z) \tag{3}$$

$$f_\text{MMS} = \text{diff}(k_\text{MMS}*\text{diff}(T_\text{MMS},x),x)+\tag{4}$$

$$\text{diff}(k_\text{MMS}*\text{diff}(T_\text{MMS},z),z)$$

and take $k_0=2$. The solution for $f_\text{MMS}$ can be obtained using [SymPy/python](https://www.sympy.org/en/index.html).

2. The *numerical* solution is obtained by discretising the equation

$$\nabla\cdot(k_\text{MMS}\nabla T) = f_\text{MMS}\tag{5}$$

and applying MMS Dirichlet boundary conditions. 

3. Since the *analytical* solution is $T_\text{MMS}$, one could easily do an error convergence test.

## Exercises
**Ex 1.1**: What are the `FDPDE_ADVDIFF` coefficients for this problem?

**Ex 1.2**: We will modify the code from [Tutorial 1](./Tutorial01_poisson1d.tex). Copy directory: `cp -r poisson_1d poisson_2d_MMS`. Rename the `.c` file as `poisson_2d_MMS.c` and change the name of executable in `Makefile`. Compile the program to make sure you did not introduce errors while working on the Makefile. 

**Ex 1.3**: Next we have to add the functions to calculate $k_\text{MMS}, T_\text{MMS}, f_\text{MMS}$. This is done in two steps with a SymPy script: 1) Run the python script `mms_poisson_2d.py` below for symbolic maths, 2) Copy the function definitions inside `poisson_2d_MMS.c`

**Ex 1.4**: Then modify the functions `FormBCList()`, `FormCoefficient()`, `ComputeAnalyticalSolution()` with correct entries for this problem.

**Ex 1.5**: Do an error convergence test. What is the slope in a plot $\log_{10}E$ versus $\log_{10}\Delta x$?

---
Contents of `mms_poisson_2d.py`
```python

def write_c_method(var,varname):
  code  = 'static PetscScalar get_'+ varname + '(PetscScalar x, PetscScalar z)\n'
  code += '{ PetscScalar result;\n'
  code += '  result = ' + ccode(var) + ';\n'
  code += '  return(result);\n'
  code += '}'  
  print(code)

# ------------------------------------------------ #
# MMS sympy: div(k*grad(T)) = f
# ------------------------------------------------ #
from sympy import *

x = Symbol('x')
z = Symbol('z')
k = Symbol('k')

k0 = 2.0

# Chosen coefficient
k = k0 + sin(2.0*pi*x)*sin(2.0*pi*z)

# Chosen solution
T = cos(2.0*pi*x)*sin(2.0*pi*z)

dTdx = diff(T,x)
dTdz = diff(T,z)

# Compute rhs
f = diff(k*dTdx,x)+diff(k*dTdz,z)

print('MMS chosen solutions:\n')
write_c_method(k,'k')
write_c_method(T,'T')
write_c_method(f,'f')
print('\n')

```


**Back to [Tutorials](./Tutorials)**\
**Back to [HOME](./Home)**
