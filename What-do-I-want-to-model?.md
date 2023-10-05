## Idea and realism
I started with the question: How could you describe fire?

In a realistic model you would have to consider things like temperature, availability of oxygen and material to burn. I decided to settle for only two quantities: fire and "food". 

On a microscopic scale (a flame) you would describe movement as a second order differential equation, i.e. all transported quantities would have a momentum and transport would be described in terms of accelerations. But on a macroscopic scale (a wildfire) it could be absolutely reasonable to assume that momentum does not matter. I decided to go for the (admittedly easier) latter approach.

## Picking it apart
At this point it is already clear that we will end up with a "chemistry-transport-model", that is a PDE that describes both chemical reactions (i.e. burning) and transport. Consequently it makes sense to describe the chemistry in absense of transport and vice versa as differential equations and then just add the both of them - literally. 

For a practical implementation if even makes sense to retain this separation in the implementation, because the chemistry-term can be described as an ordinary differential equation (ODE) whose solution only depends on the selected time integration method whereas the transport-term must be modeled using a partial differential equation (PDE) whose solution additionally depends on the spatial discretization.

## Chemistry

TBD

## Transport

TBD