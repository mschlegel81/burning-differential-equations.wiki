## Idea and realism
I started with the question: How could you describe fire?

In a realistic model you would have to consider things like temperature, availability of oxygen and material to burn. I decided to settle for only two quantities: fire and "food". 

On a microscopic scale (a flame) you would describe movement as a second order differential equation, i.e. all transported quantities would have a momentum and transport would be described in terms of accelerations. But on a macroscopic scale (a wildfire) it could be absolutely reasonable to assume that momentum does not matter. I decided to go for the (admittedly easier) latter approach.

## Picking it apart
At this point it is already clear that we will end up with a "chemistry-transport-model", that is a PDE that describes both chemical reactions (i.e. burning) and transport. Consequently it makes sense to describe the chemistry in absense of transport and vice versa as differential equations and then just add the both of them - literally. 

For a practical implementation if even makes sense to retain this separation in the implementation, because the chemistry-term can be described as an ordinary differential equation (ODE) whose solution only depends on the selected time integration method whereas the transport-term must be modeled using a partial differential equation (PDE) whose solution additionally depends on the spatial discretization.

## Chemistry

The following basic Ideas go into the chemistry equations:
* Food should (re-)grow; independent from fire
* Fire should grow if food exceeds a certain threshold. Growth should be proportional to fire and to the difference to the "growth-threshold"
* Food and fire should both stay below a certain "cap".
  * _**What did not work well:**_  Enforcing the cap from the outside, i.e. capping the values in each time step. Enforced capping introduces additional nonlinearities which makes the system more difficult to solve.
  * Solution: Use logistic growth instead
* Food and fire should always be non-negative
  * _**What did not work well:**_  Enforcing the cap from the outside, i.e. capping the values in each time step.
  * Solution: Tweak the chemistry equations, so that negative values always lead to more growth, not to an escape to negative infinity. While this does not actually prevent negative values from ocurring, it solves the problem of "explosion into negative infinity".
* Fire should shrink if food is below a certain threshold. Shrinking should be proportional to fire and to the difference to the "die-threshold"

This being said, the chemistry can be written as:

d _food_/dt = |_food_| * (GROW_BACK_FACTOR * (1 - _food_/FOOD_CAP) - _fire_ * CONSUMPTION_SPEED)

d _fire_/dt = 0 **if** DIE_THRESHOLD < _food_ < GROWTH_THRESHOLD

d _fire_/dt = GROWTH_SPEED * (_food_ - GROWTH_THRESHOLD) * |_fire_| * (1 - _fire_/FIRE_CAP) **if** _food_ >= GROWTH_THRESHOLD

d _fire_/dt = DIE_SPEED (_food_ - DIE_THRESHOLD) * _fire_ **if** _food_ <= DIE_THRESHOLD

Note that the absolute values |_x_| ocurring in the equations are only necessary for introducing a "soft cap" to non-negative values.
The caps are constant at 10, while the remaining parameters are "free", but should always be positive.

This leaves us with 6 free parameters for the chemistry:
* Food related:
  * GROW_BACK_FACTOR
  * CONSUMPTION_SPEED
* Fire related:
  * GROWTH_SPEED
  * DIE_SPEED
  * GROWTH_THRESHOLD
  * DIE_THRESHOLD

## Transport

The idea for transport is simple: fire should move along the food gradient, food should move along the fire gradient.

In other words:

d _food_ / dt = FOOD_SPEED * grad(_fire_) * d _food_ / dx

d _fire_ / dt = FIRE_SPEED * grad(_food_) * d _fire_ / dx

This leads to two free parameters for the transport equation, namely the "speeds" (which are actually more like speed factors...).