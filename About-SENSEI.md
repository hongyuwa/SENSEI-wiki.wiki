## Contents

- [Discretization](#discretization)
- [Indexing Documentation](#indexing-documentation)

## Discretization
- Grids:
    - 2D / 3D
    - Structured
    - Single-Block / Multi-Block
- Governing Equations:
    - Euler / Navier-Stokes Equations
- Assumptions:
    - Perfect Gas, Negligible Body Forces
- Inviscid Fluxes:
    - Roe
    - Van Leer
    - Steger-Warming
    - Steger-Warming + Buning SP Fix
    - AUSM
    - AUSM+
- Slope Limiters:
    - OSPRE
    - Van Albada
    - Van Leer
    - minmod
    - superbee
    - Michalak
- Viscous Fluxes:
    - Green-Gauss Gradients

## Indexing Documentation

Since SENSEI is a cell-centered, rather than node-centered, finite volume code, there
is a need to create several sets of indices.

The first is the node indices, that go from 1 to imax, jmax, or kmax.
The second is the cell indices, which go from 1 to i_cells, j_cells, or k_cells.
This looks something like:

GC -1 | GC 0 |*****cell 1*****|*****cell 2*****| ..... |*****cell i_cells-1*****|*****cell i_cells*****| GC i_cells+1 | GC i_cells +2

    node 0  node 1           node 2           node 3  node i_cells-1           node icells          node imax      node imax+1

Where, GC stands for ghost cell. In SENSEI, two layers of ghost cells are used. Node 0 and node imax+1 are created through extrapolation so they are not from the grid (.grd) file.

The viscous flux requires a special sub grid, where control volumes are centered on each cell face. This is because the Green-Gauss gradients are applied to calculate the gradients on each cell face.
In SENSEI, the volumes are indexed by a direction and which cell/node they correspond to. This means that a sub cell centered on a xi face that goes between cells (1,3,4) and (2,3,4) would be indexed to (2,3,4) since it is centered at node 2, the node between cells (1,:,:) and (2,:,:).

This sub cell has six faces, two at cell centers and four centered on cell edges. For our example, the xi faces of (1,3,4) and (2,3,4), these are the two cell centered faces and have cell centered indices.