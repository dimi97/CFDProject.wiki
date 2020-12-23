Under construction.

This is a recreation of a program found on ohllab.org to simulate heat flow in a container filled with liquid using the Boussinesq approximation. 

The original code by Nguyen Dang Minh can be found [here](http://ohllab.org/CFD_course/Minh%2520FDM%2520Boussinesq.html).

![](https://www.researchgate.net/publication/304401790/figure/fig3/AS:385607042912264@1468947292041/A-finite-difference-mesh.png)

## Governing Fluid Dynamics equations:

The 2D Navier-Stokes equation for a non-compressible fluid:

![](https://latex.codecogs.com/gif.latex?%5Crho_0%5Cfrac%7B%5Cpartial%20%5Cmathbf%7Bu%7D%7D%7B%5Cpartial%20t%7D&plus;%5Crho_0%5Cmathbf%7Bu%7D%20%5Ccdot%20%5Cnabla%20%5Cmathbf%7Bu%7D%3D-%20%5Cnabla%20P&plus;%5Crho_0%5Cnu%20%5Cnabla%5E%7B2%7D%20%5Cmathbf%7Bu%7D&plus;%5Crho%5Cmathbf%7Bg%7D)

Where we used the **Boussinesq approximation**, neglecting variations in the density for the fluid everywhere except for the term containing g.