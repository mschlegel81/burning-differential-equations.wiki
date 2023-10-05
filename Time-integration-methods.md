## General considerations
I decided to only use explicit methods - mainly because I didn't want to go into the trouble of calculating or approximating the Jacobian. 

A short test showed that splitting methods were of little use. Two splittings are in principle possible. One is to split chemistry and transport - but this only makes sense if the chemistry is a lot faster than the transport. In the parametrizations I tested the opposite was more frequently the case. Another splitting might concern the spatial domain: solve different spatial regions with different time steps. Since I already have some experience with multirate methods I was actually eager to try this, but my attempts showed that the overhead of this splitting by far outweighed its benefits.

And finally: I only considered methods with automatic time step adaptation, i.e. methods that "find the right time step" based on a given error tolerance.

All of these considerations together seemed to tie me down to explicit embedded Runge Kutta Methods.

## Order

As with the spatial discretizations, the term "order" will come up here as well. But now it refers to the order of convergence with respect to the time step size.

## Methods from the literature

When you search for "embedded explicit Runge Kutta Methods" (EERK) the following three will reliably show up:

### Heun-Euler
...because it is the simplest possible EERK.
* Combines Heun's and Euler's method -> 2nd order 

### Bogacki-Shampine
...because it is particularly efficient.
* Pro forma it is a 4-stage method, but the last stage (the error estimation stage) can be reused in the next time step, which in practice reduces the cost to that of a 3-stage method
* 3rd order accurate

### Cash-Carp
...because it is particularly accurate.
* A 5-stage, 5th order method
* To be used mainly when going for low error tolerances

## Newly designed Runge-Kutta Methods

Well this is a bit embarassing, but it is a story worth telling.

Looking at Bogacki-Shampine, I decided to construct a similar method but to fix a flaw that I thought I had spotted. Usually the order conditions for Runge Kutta methods are derived based on a linear test equation. What - I thought - if I try to solve a quadratic test equation instead. In theory this should yield a better method, right?

Well... yes and no. I was able to construct a method that satisfies not only the (ordinary) linear order conditions up to order 3, but also quadratic order conditions. It later showed however, that

* Bogacki-Shampine already satisfied the very same conditions and
* I had acidentially reinvented SSP (strong stability preserving) methods

Still, the method I called "SSP-EERK 3rd order" is quite useful.

Trying to go one order higher to "SSP-EERK 4th order" was not quite as successful. The method is okay(ish), but it cannot really compete with it's 3rd order counterpart or with Bogacki-Shampine when it comes to performance at relatively high error tolerances.

## Multistep methods

The issue with multistep methods is that the time step size must stay the same. Otherwise the method breaks. After all it is constructed with the assumption of one (fixed) time step size.

However calculating the coefficients of a multistep method for a given history of time step sizes is comparatively easy. You only have to find an interpolating polynomial, which means solving a small linear system of equations - something that can be done with the Gauss-Jordan algorithm.

While embedded Runge-Kutta methods use an error estimation stage to approximate the highest order term of the approximation (This is no typo. It really is an meta-approximation), with multistep methods we can simply extract the highest order term directly. Moreover, we can do this a priori - we can estimate how big the time step can be _before_ taking the step - in contrast to EERKs where error estimation is bound to happen a posteriori, rejecting a time step after all the effort of taking it. This looked very promising indeed!

Next up, we might use a lower order approximation through more points, i.e. instead of looking for an interpolating polynomial we look for an approximating polynomial. This adds one more degree of freedom to this family of methods.

With all of that, for (temporarily) constant time step sizes and for "number of steps" = "order", the constructed method is exactly the Adams-Bashforth-Method of the respective order.

In practice, the 3rd order 3-step method performs best. For a range of parameterizations, this method is the fastest you can do. For other parameterizations - especially those including fast transport - the EERKs "SSP-EERK 3rd order" and Bogacki-Shampine perform better.