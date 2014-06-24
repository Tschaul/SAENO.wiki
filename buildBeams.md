The program generates an isotropic distribution of unit vectors (representing the beam orientations) and tablizes the potential funtion.

| name | type | default | explanation |
| ---- | ---- | ------- | ----------- |
| BEAMS | integer | 300 | Size of isotropic set of unitvectors for the computation of forces and stiffness. |
| EPSMAX | float | 4.0 | Maximal tabelized value of stretch for the potential function of the fibers |
| EPSSTEP | float | 0.0001 | Tablization step of potential function |
| K_0 | float | 1.0 | initial stiffness parameter of potential function in Pa |
| D_0 | float | 10000 | Buckling coefficient parameter of potential function |
| L_S | float| 0.0 | Onset of strain stiffening parameter of potential function |
| D_S | float |	10000 |	Strain stiffening coefficient parameter of potential function |
