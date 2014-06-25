The program tries to solve the previously defined boundary value problem (desired nodal forces <img src="http://latex.codecogs.com/svg.download?\underline{f_{d}}">
 ), by minimizing the residual force. For that it iterativly calculates the current nodal forces <img src="http://latex.codecogs.com/svg.download?\underline{f}">
 , as well as the current stiffness matrix <img src="http://latex.codecogs.com/svg.download?\underline{\underline{\mathbf{K}}}">
 , which is given by the derivativ of the nodal forces by the nodal displacements <img src="http://latex.codecogs.com/svg.download?\underline{u}">. With both the residual force can be written as a Taylor series to the first order.

<img src="http://latex.codecogs.com/svg.download?\underline{f_{r}}=\underline{f_{d}}-\underline{f}-\underline{\Delta%20u}\cdot\underline{\underline{\mathbf{K}}}\overset{!}{=}\underline{0}">


This linear set of equations is solved using conjugate gradient method.
