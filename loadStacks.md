The program loads both stacks of images: the alive stack (`STACKA`), in which the collagen gel is under stress, and the relaxed stack (`STACKR`) in which the collagen gel is relaxed. The filenames of the images of both stacks are given to the program as format string for the *sprintf*-function of C++. All integers ranging from `ZFROM` to `ZTO` are then also put into the *sprintf*-function as values and the images with the resulting filenames are loaded. The filenames must include the full path to the files.

As a first step after the loading, the global drift is extracted, by finding the shift vector which produces the best overlap of both full stacks. For that it first test the shift vectors on a three-dimensional raster ranging from -`DRIFT_RANGE` to `DRIFT_RANGE` in steps of `DRIFT_STEP` in all dimensions. It then starts with the optimal shift vector and further refines it using the [downhill-simplex method](http://en.wikipedia.org/wiki/Downhill_simplex).

The next step is to alligning the two stacks, in order to get rid of artefacts due to time dependend stage drift during the measurement. The program replaces every image of the relaxed stack by a sum of images of the relaxed stack which best reproduces the corresponding image of the alive stack. So for every image of the relaxed stack it computes the crosscorrelation with the corresponding voxel-shifted images of the alive stack.
```
S(z,dx,dy,dz)=crosscorrelation(...
    stack2(:,:,z),...
    circshift(stack1(:,:,z+dz),[dx dy]));
```
The shift with the maximal crosscorrelation value is found. Using a center of mass approach the optimum of the discretized function *S* is identified with subpixel accuracy. Then the correspondingly shifted image is calculated by weighted interpolation of the shifted images.
