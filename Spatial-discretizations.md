This one is really according to the text books. There are four relevant transport schemes, each of which can be chosen at runtime. I will not describe them in detail here, just give a short overview.

## Order 
...in this context means the order of convergence with respect to the resolution. E.g. if a method has "order _n_", then reducing the grid size by a factor of _k_ (or increasing the resolution by a factor of 1/_k_) will lead to a reduction of the discretization error by a factor of _k_^_n_.

## 2D from 1D
All transport schemes described here apply to one dimensional transport. To transport in two dimensions, these transport schemes have to be applied to both axes independently.

## First order upwind
* 2-cell-stencil (actually 1-cell once we know the sign of the flow)
* simple
* TVD (total variation diminishing)
* very diffusive

All "upwind" methods have in common that they have an asymetric stencil. Dependent on the sign of the flow the stencil is shifted in one or the other direction. In the case of first order upwind this can be illustrated as the flow _leaving_ a cell being proportional to the transport speed (at the cell boundary) and the concentration in that cell.

## Second order central
* 2-cell-stencil
* simple
* Non-TVD; leads to over- and undershoots. May violate preservation of mass.

While this method may be "no good" on the first look, it is by far the fastest on this list. This is because it uses the smallest possible stencil and - opposed to first order upwind - does not even need the case distinction based on the sign of the transport.

## Third order upwind
* 4-cell-stencil (actually 3-cell once we know the sign of the flow)
* accurate
* Non-TVD; leads to over- and undershoots, but not as extreme as second order central does. May violate preservation of mass.

Note that there are acutally different "third order upwind" methods, which differ slightly in the constants used. Roughly speaking one tries to reconstruct a polynomial so that the values of the cell _at the center_ are interpolated while the other one reconstructs a polynomial so that the _average over the cell_ is correct. Since we use a finite volume approach, we naturally select the latter one.

## Third order upwind with flux limiting
* 4-cell-stencil
* accurate
* TVD

This is the method that you should use (most of the time). In a sense this discretization is a hybridization of all of the above, taking the most accurate method available under the constraint of strictly preserving accuracy.