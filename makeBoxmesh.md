# Description

The program generates a tetrahedral mesh on a cubic lattice. Additionally the outer parts of the mesh can be stretched, to have a high resolution inside a cubic region in the middle but still simulate a large section of a collagen gel. The origin of the coordinate system will be the center of the stack.

[[/media/boxmesh.png]]

# Table of Parameters

| name | [type](./ConfigFile) | default | explanation |
| ---- | ---- | ------- | ----------- |
| BM_GRAIN | float | 15.0 |	Lattice parameter of the created boxmesh in meter. |
| BM_N | integer | 20 |	Size of boxmesh in gridpoints. |
| BM_MULOUT | float | 1 | If set >1, the programm will rise the lattice parameter linearly from BM_RIN on. The outmost points will be shifted by the factor MULOUT. |
| BM_RIN | float | 0 | If not set to 0, the programm will rise the lattice parameter linearly beyond BM_RIN. Unit is meter. |

# Console Output

### Start
```
MAKE BOXMESH
```

### During execution

```
 1↓
157464 coords
```
1: Number of nodes in the generated mesh.

### Warnings
