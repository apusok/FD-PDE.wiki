# FDPDEType: FDPDE_ADVDIFF

**Advection-diffusion(-reaction) equation**

Conservation of energy, chemical species, or evolution of porosity have the general form of hyperbolic equation

<img src="eqs/advdiff.png" width="60%" />

where $Q$ is the unknown (i.e., temperature), while the coefficients $A$, $B$, $C$, $\textbf{u}$ (velocity) need to be defined by the user. 

The FDPDE_ADVDIFF coefficients and unknowns are located on the staggered grid in the following way

<img src="figs/stencil_advdiff.png" width="60%" />

where:
- A is a scalar field located in centers A (dof=0), 
- B is scalar field located on faces, Bx (dof=0), Bz (dof=0),
- C is scalar field located in centers (dof=1),
- u is vector field located on faces, u = [ux (dof=1), uz (dof=1)],

### Time-stepping schemes
The following time stepping schemes are implemented
- TS_FORWARD_EULER
- TS_BACKWARD_EULER
- TS_CRANK_NICHOLSON

and are set with
```
FDPDEEnthalpySetTimeStepSchemeType(fd,timesteptype);
```

### Advection schemes
The following advection schemes are implemented
- ADV_UPWIND
- ADV_UPWIND2
- ADV_UPWIND_MINMOD
- ADV_FROMM

and are set with
```
FDPDEEnthalpySetAdvectSchemeType(fd,advtype);
```

Please consult the [Manual](https://drive.google.com/file/d/1eMRSPnwmhr6tx4p1jTDj8rqTavWykSwH/view?usp=sharing) for theory and details on the time-stepping and advection schemes. 

### See **[Tests](./Tests)** for examples with FDPDE_ADVDIFF

**Back to [User guide](./User_guide)**\
**Back to [HOME](./Home)**