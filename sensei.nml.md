The default namelist should be in the repository as sensei.nml. If this is not the case complain to the person who last committed.

This wiki page explains what each entry means and other useful information about the namelist.
If you notice any omissions or discrepancies please fix or ask the person who changed the namelist to fix.
The namelist is split into groups (the headings on this page) with several variables in each group.
For each variable a description, data type, and default value must be given.
If applicable also give a list of possible values, other special values, or general notes.

TODO: make a script and format namelist.F90 so that this list is automatically generated.

# project
* `job_name`
    ```
    Description: Name of the current job. Same name as the grid and BC file
                 (<job_name>.grd, <job_name..bc).
    Data Type: string
    Default Value: 'sensei'
    ```
* `flow_eqn`
    ```
    Description: Governing equations being solved.
    Data Type: string
    Default Value: 'euler'
    Possible Values: 'euler'      - inviscid Euler equations
                     'laminar_ns' - laminar Navier-Stokes equations
                     'rans'       - turbulent Reynolds-Averaged Navier-Stokes
                                    equations (will read [[turb.nml]])
    ```
* `is_axisymmetric`
    ```
    Description: Should the 2D grid be treated as axisymmetric?
    Data Type: boolean
    Default Value: false
    ```
* `desired_primal_order`
    ```
    Description: What order scheme is desired?
    Data Type: Integer
    Default Value: 1
    Possible Values: >= 1 (<=2 for MUSCL)
    ```
* `verbose_level`
    ```
    Description: What level of warnings do you want?
    Data Type: Integer
    Default Value: 0
    Special Values: 0 - Only see always warning
                    1 - Only see always and sometimes warning
                    2 - See all warnings
    ```
* `primal_restart`
    ```
    Description: Are you starting from a previous run
                 (starts from <job_name>.rst) or not?
    Data Type: boolean
    Default Value: false
    ```
* `restart_save_freq`
    ```
    Description: How often do you want to output a restart file
                 (<job_name>_[ab].rst)?
    Data Type: integer
    Default Value: -1
    Special Values: -1 - only save at the final iteration
    ```
* `residual_print_freq`
    ```
    Description: Sets how often to print the residual to screen and file.
    Data Type: integer
    Default Value: 1
    ```
* `soln_save_freq`
    ```
    Description: Sets how often to write the solution to a file.
    Data Type: integer
    Default Value: -1
    Special Value: -1 - only save the final solution
    ```
* `system_out_freq`
    ```
    Description: Sets how often to write the linear system to a file.
    Data Type: integer
    Default Value: -1
    Special Value: -1 - only save the final linear system
    ```
* `force_out_freq`
    ```
    Description: Sets how often to write the forces to a file.
    Data Type: integer
    Default Value: -1
    Special Value: -1 - only save the final force
    ```

# grid
* `mg_levels` [currently not working]
    ```
    Description: Number of multigrid levels.
    Data Type: integer
    Default Value: 1
    Possible Values: >=1
    ```
* `sequence_levels` [currently not working]
    ```
    Description: Number of levels for grid sequencing.
    Data Type: integer
    Default Value: 1
    Possible Values: >=1
    ```
* `fine_grid_restart`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```
* `fine_grid_restart_solve`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```
* `n_ghost_cells`
    ```
    Description: Number of ghost cells in each direction.
    Data Type: integer, dimension(3)
    Default Value: 3*3
    ```
* `rst_input_fmt`
    ```
    Description: Format for inputting restart file.
    Data Type: string
    Default Value: 'ascii'
    Possible Values: 'ascii' - human readable
                     'sdf'   - binary format
    ```
* `rst_output_fmt`
    ```
    Description: Format for outputting restart file.
    Data Type: string
    Default Value: 'ascii'
    Possible Values: 'ascii' - human readable
                     'sdf'   - binary format
    ```

# fluid
* `gamma`
    ```
    Description: Ratio of specific heats.
    Data Type: real
    Default Value: 1.4
    ```
* `pr`
    ```
    Description: The (laminar) Prandtl number.
    Data Type: real
    Default Value: 0.72
    ```
* `mol_weight`
    ```
    Description: Molucular weight in kg/kmol.
    Data Type: real
    Default Value: 28.97
    Special Values: 28.97  - air
                    31.999 - oxygen
                                28.013 - nitrogen
    ```
* `mu`
    ```
    Description: Viscosity in kg/(m*s). Used when viscosity_law = 'constant'.
    Data Type: real
    Default Value: 1.7894e-5
    ```
* `viscosity_law`
    ```
    Description: Viscosity law to use.
    Data Type: string
    Default Value: 'sutherlands'
    Possible Values: 'sutherlands' - Sutherland's Law
                     'constant'    - use value of mu given
    ```

# flux
* `higher_order_scheme`
    ```
    Description: Scheme for higher order methods.
    Data Type: string
    Default Value: 'muscl'
    Possible Values: 'muscl'
                     'kexact'
                     'dseno'
    ```
* `flux_scheme`
    ```
    Description: Flux scheme to use.
    Data Type: string
    Default Value: 'vanleer'
    Possible Values: 'vanleer'
                     'roe'
                     'sw'
                     'swb'
                     'ausm'
                     'ausm+'
    ```
* `muscl` [is this variable neccessary or just add another option 'none' to
           higher_order_scheme]
    ```
    Description: Use MUSCL (true) or first order (false) when
                 higher_order_scheme = 'muscl'.
    Data Type: boolean
    Default Value: true
    ```
* `kappa`
    ```
    Description: Kappa variable for muscl extrapolation.
    Data Type: real
    Default Value: -1
    Special Values: -1  - Fully up-winded
                    0   - up-wind biased
                    1/3 - 3rd order upwind biased
                    1/2 - Leonard's QUICK
        1   - central
    ```
* `flux_lim`
    ```
    Description: Flux limiter to use.
    Data Type: string
    Default Value: 'none'
    Possible Values: 'none'
                     'ospre'
                     'vanalbada'
                     'vanleer'
                     'minmod'
                     'superbee'
                     'michalak'
                     'first_order'
    
    ```
* `first_order`
    ```
    Description: Number of iterations to run first order accurate.
    Data Type: integer
    Default Value: -1
    Special Values: -1 - start higher order
    ```
* `freeze_lim`
    ```
    Description: Number of iterations at which to freeze the limiters.
    Data Type: integer
    Default Value: -1
    Special Values: -1 (never freeze limiters)
    ```
* `order`
    ```
    Description: Order to be used in the kexact or dseno schemes.
    Data Type: integer
    Default Value: 1
    Possible Values: ???
    ```

# lhs
* `solver_type`
    ```
    Description: Type of implicit solver to use.
    Data Type: string
    Default Value: 'bicgstab'
    Possible Values: 'gmres'
                     'cg'
                     'cgnr'
                     'cgne'
                     'bicg'
                     'cgs'
                     'bicgstab'
    ```
* `first_order_lhs`
    ```
    Description: Should implicit LHS be first order (for stability) or second
                 order.
    Data Type: boolean
    Default Value: true
    ```
* `jacobian`
    ```
    Description: Type of LHS jacobian to be used (can be different than RHS for
                 stability).
    Data Type: string
    Default Value: 'vanleer'
    Possible Values: 'vanleer'
                     'roe'
                     'sw'
                     'swb'
                     'ausm'
                     'ausm+'
    Note: vanleer and steger-warming appear to be the most stable.
    ```
* `krylov_size`
    ```
    Description: Size of the Krylov subspace
    Data Type: integer
    Default Value: 15
    ```
* `n_restarts`
    ```
    Description: Number of restarts in the Krylov subspace method.
    Data Type: integer
    Default Value: 5
    ```
* `n_iterations`
    ```
    Description: Maximum number of iterations for the linear solver.
    Data Type: integer
    Default Value: 100
    ```
* `relative_tolerance`
    ```
    Description: Relative tolerance for the linear solver
    Data Type: real
    Default Value: 1e-6
    ```
* `absolute_tolerance`
    ```
    Description: Absolute tolerance for the linear solver
    Data Type: real
    Default Value: 1e-10
    ```

# time_stepping
* `solver`
    ```
    Description: Solver type.
    Data Type: string
    Default Value: 'explicit'
    Possible Values: 'explicit'
                     'implicit'
    ```
* `rk_steps`
    ```
    Description: Number of Runge-Kutta  steps for explicit scheme
    Data Type: integer
    Default Value: 4
    Special Values: usually 1,2, or 4
    ```
* `cfl`
    ```
    Description: Initial CFL number for solve.
    Data Type: real, dimension(2)
    Default Value: 2*(-.5)
    Note: cfl, cfl_max, ramp_sart, and ramp_end all have 2 values. The first
          corresponds to first-order iterations, the second to second-order
          iterations.
    ```
* `cfl_max`
    ```
    Description: Maximum CFL number for solve.
    Data Type: real, dimension(2)
    Default Value: 2*(-.5)
    Note: cfl, cfl_max, ramp_sart, and ramp_end all have 2 values. The first
          corresponds to first-order iterations, the second to second-order
          iterations.
    ```
* `ramp_start`
    ```
    Description: Initial iteration to begin CFL ramping.
    Data Type: integer, dimension(2)
    Default Value: 2*0
    Note: cfl, cfl_max, ramp_sart, and ramp_end all have 2 values. The first
          corresponds to first-order iterations, the second to second-order
          iterations.
    ```
* `ramp_end`
    ```
    Description: Final iteration to end CFL ramping.
    Data Type: integer, dimension(2)
    Default Value: 2*0
    Note: cfl, cfl_max, ramp_sart, and ramp_end all have 2 values. The first
          corresponds to first-order iterations, the second to second-order
          iterations.
    ```
* `global_dt`
    ```
    Description: Do you want to perform global (true) or local (false)
                 time-stepping?
    Data Type: boolean
    Default Value: false
    ```
* `prescribed_dt`
    ```
    Description: Do you want to use a prescribed value for the time step?
    Data Type: boolean
    Default Value: false
    ```
* `dt_set`
    ```
    Description: Time step size when prescribed_dt = true
    Data Type: real
    Default Value: 0.001
    ```
* `tolerance`
    ```
    Description: Tolerance for iterative residual convergence
    Data Type: real
    Default Value: 1e-9
    Special Values: Typically 1e-12
    ```

# flow_init
* `rho_init`
    ```
    Description: Initial condition for density in up to 11 different zones.
    Data Type: real, dimension(11)
    Default Value: 1.225
    ```
* `vel_init`
    ```
    Description: Initial condition for velocity in up to 11 different zones.
    Data Type: real, dimension(3,11)
    Default Value: [300, 0, 0]
    ```
* `temp_init` [not sure if this is used]
    ```
    Description: Initial condition for temperature in up to 11 different zones.
    Data Type: real, dimension(11)
    Default Value: 300
    ```
* `p_init`
    ```
    Description: Initial condition for pressure in up to 11 different zones.
    Data Type: real, dimension(11)
    Default Value: 101325
    ```
* `turb_init`
    ```
    Description: Initial condition for up to 4 turbulence variables in up to 11
                 different zones.
    Data Type: real, dimension(4,11)
    Default Value: 4*0
    ```

# bc
* `bc_order`
    ```
    Description: Accuracy for the boundary conditions.
    Data Type: integer
    Default Value: 2
    ```
* `apply_bc_at`
    ```
    Description: Where to apply the boundary conditions.
    Data Type: string
    Default Value: 'ghost'
    Possible Values: 'ghost'
                     'face'
    ```

# exact
* `use_exact`
    ```
    Description: Does an exact solution exist that you want to use?
    Data Type: boolean
    Default Value: false
    ```
* `exact_solution`
    ```
    Description: Exact solution to use.
    Data Type: string
    Default Value: 'none'
    Possible Values: ???
    ```
* `mms_number`
    ```
    Description: MMS case to use.
    Data Type: int
    Default Value: -1
    Possible Values: -1 - not an MMS case
                                 ???
    ```
* `mms_config_file`
    ```
    Description: MMS namelist file.
    Data Type: string
    Default Value: 'mms.config'
    ```
* `flux_source`
    ```
    Description: ???
    Data Type: boolean
    Default Value: true
    ```
* `quadorder`
    ```
    Description: Order of quadrature to evaluate exact solution.
    Data Type: integer
    Default Value: 2
    Possible Values: [1,???]
    ```
* `grid_order` [not sure if this is actually implemented for anything other
                than 1]
    ```
    Description: Order to represent geometry.
    Data Type: integer
    Default Value: 1
    Possible Values: [1,???]
    ```

# tecplot_io
* `primitive`
    ```
    Description: Do you want to output primitive (true) or conserved (false)
                 variables?
    Data Type: boolean
    Default Value: true
    ```
* `source_terms`
    ```
    Description: Do you want to output source terms?
    Data Type: boolean
    Default Value: false
    ```
* `residuals`
    ```
    Description: Do you want to output residuals?
    Data Type: boolean
    Default Value: false
    ```
* `limiters`
    ```
    Description: Do you want to ouput limiter values?
    Data Type: boolean
    Default Value: false
    ```
* `include_ghost_cells`
    ```
    Description: DO you want to include ghost cells in output?
    Data Type: boolean
    Default Value: false
    ```

# te_estimation
* `kexact_order`
    ```
    Description: ???
    Data Type: integer
    Default Value: 4
    ```
* `weak_form`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```
* `grid_order` [FIXME: defined twice]
    ```
    Description: ???
    Data Type: integer
    Default Value: 1
    ```
* `te_method`
    ```
    Description: ???
    Data Type: string
    Default Value: 'cr-kexact'
    Possible Values: ???
    ```
* `compute_all_te`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```
* `node_output`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```
* `interp_order`
    ```
    Description: ???
    Data Type: integer
    Default Value: 1
    ```
* `te_filter_size`
    ```
    Description: ???
    Data Type: integer
    Default Value: 1
    ```
* `te_adapt`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```

# de_estimation
* `residual_de_method`
    ```
    Description: ???
    Data Type: string
    Default Value: 'none'
    Possible Values: ???
    ```
* `compute_residual_de`
    ```
    Description: ???
    Data Type: boolean
    Default Value: false
    ```
* `linear_ete`
    ```
    Description: ???
    Data Type: boolean
    Default Value: true
    ```
# parallel
* `omp_nodes`
    ```
    Description: Number of OpenMP nodes to use.
    Data Type: integer
    Default Value: 1
    ```
* `mpi_nodes`
    ```
    Description: Number of MPI nodes to use.
    Data Type: integer
    Default Value: 1
    ```

# adjoint_setup
* `adjoint`
    ```
    Description: Do you want adjoint solve?
    Data Type: boolean
    Default Value: false
    ```
* `adj_cfl`
    ```
    Description: CFL number for adjoint solve.
    Data Type: real
    Default Value: 50
    ```
* `adj_iterations`
    ```
    Description: Max number of iterations for adjoint solve.
    Data Type: integer
    Default Value: 1000
