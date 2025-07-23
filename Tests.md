# Tests

| Test name | Python | Error convergence | Test type | FD-PDE/Object |
| --- | --- | --- | --- | --- |
| test_fdpde.c | - | - | unit | generic |
| test_dmstagbclist.c | - | - | unit | BClist |
| test_dmstagoutput.c | - | - | unit | I/O |
| test_dmstagoutput_read.c | - | - | unit | I/O |
| test_stokes_solcx.c | yes | yes | analytic | FDPDE_STOKES |
| test_stokes_mor.c | yes | - | analytic | FDPDE_STOKES |
| test_stokes_solcx_vargrid.c | yes | - | unit | FDPDE_STOKES / variable grid |
| test_stokes_lid_driven.c  | yes | yes | analytic | FDPDE_STOKES |
| test_trueboundary.c | - | - | unit | BCList |
| test_stokesdarcy2field_mms_katz_ch13.c | yes | yes | MMS | FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_rhebergen-siam-2014.c | yes | yes | MMS | FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_mms_compare_nd.c | yes | yes | MMS | FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy3field_mms_bulkviscosity.c | yes | yes | MMS | FDPDE_STOKESDARCY3FIELD |
| test_advdiff_laplace.c | yes | - | analytic | FDPDE_ADVDIFF |
| test_advdiff_elman.c | yes | - | analytic | FDPDE_ADVDIFF |
| test_advdiff_advtime.c | yes | - | analytic | FDPDE_ADVDIFF |
| test_advdiff_mms_2d_diffusion.c | yes | yes | MMS | FDPDE_ADVDIFF |
| test_advdiff_mms_convergence.c | yes | yes | MMS | FDPDE_ADVDIFF |
| test_advdiff_periodic.c | yes | - | analytic | FDPDE_ADVDIFF |
| test_stokesdarcy2field_mms_porosity.c | yes | yes | MMS | FDPDE_ADVDIFF / FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_beam.c | yes | - | analytic | FDPDE_STOKESDARCY2FIELD / Phase-field |
| test_stokesdarcy2field_plume.c | yes | - | analytic | FDPDE_STOKESDARCY2FIELD / Phase-field |
| test_dmstag_phasemethod.c  | yes | - | unit | Phase-field |
| test_effvisc_mms.c | yes | yes | MMS | FDPDE_STOKES / FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_rt.c | yes | - | Rayleigh-Taylor benchmark | FDPDE_STOKES / Phase-field |
| test_stokesdarcy2field_rt2.c | yes | - | Rayleigh-Taylor benchmark | FDPDE_STOKES / Phase-field |
| test_stokesdarcy2field_vep_0d_expansion.c | yes | - | analytic | FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_vep_0d_shear.c | yes | - | analytic | FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_vep_inclusion.c | yes | - | Shear localisation benchmark | FDPDE_STOKESDARCY2FIELD |
| test_stokesdarcy2field_vp_inclusion.c | yes | - | Shear localisation benchmark | FDPDE_STOKESDARCY2FIELD |
| test_vp_inclusion_gerya.c | yes | - | Shear localisation benchmark | FDPDE_STOKESDARCY2FIELD |
| test_plastic_indenter.c | yes | - | Plasticity benchmark | FDPDE_STOKES |
| test_enthalpy_1d_solidification_TC.c | yes | - | analytic | FDPDE_ENTHALPY |
| test_enthalpy_1d_eutectic_solidification.c | yes | - | analytic | FDPDE_ENTHALPY |
| test_enthalpy_2d_diffusion.c | yes | - | analytic | FDPDE_ENTHALPY |
| test_enthalpy_periodic.c | yes | - | analytic | FDPDE_ENTHALPY |
| test_composite_laplace.c  | - | - | unit | FDPDE_COMPOSITE |
| test_coupling.c  | - | - | unit | Coupled solver |
| test_decoupled_convection.c | yes | - | Mantle convection benchmark | FDPDE_STOKES |
| test_convection_stokes_periodic.c | yes | - | - | FDPDE_STOKES |
| test_material_point.c | - | - | unit | Marker-in-cell |
| test_dmswarm_project.c | - | - | unit | Marker-in-cell |
| test_stokes_rt.c | Paraview | - | Rayleigh-Taylor benchmark | FDPDE_STOKES / Marker-in-cell |
| test_stokes_rt_compare_pic_phasefield.c | yes | - | Rayleigh-Taylor benchmark | FDPDE_STOKES / Marker-in-cell / Phase-field |
| test_stokesdarcy2field_vep_inclusion_pic.c | yes | - | Shear localisation benchmark | FDPDE_STOKESDARCY2FIELD / Marker-in-cell |


**Back to [HOME](./Home)**
