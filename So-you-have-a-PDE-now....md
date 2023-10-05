## The eulerian approach

One common way of modeling PDEs is to use an Eulerian approach. The basic idea is simple: split up your domain in cells and describe the transported quantities as "concentrations" within these cells. Each cell then is assigned one scalar per transported quantity which describes the average value of this quantity within the cell.

## The method of lines

This is once more a well established approach and I could link to dozens of text books here if I weren't so lazy. You can certainly find it under that name.

The idea here is to first discretize the PDE in space. This discretization yields an ordinary differential equation (ODE) which then can be solved ("integrated") in time.