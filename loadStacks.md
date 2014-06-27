# Description

The program loads both stacks of images: the alive stack (`STACKA`), in which the collagen gel is under stress, and the relaxed stack (`STACKR`) in which the collagen gel is relaxed. The filenames of the images of both stacks are given to the program as format string for the *sprintf*-function of C++. All integers ranging from `ZFROM` to `ZTO` in steps of `JUMP` are then put into the *sprintf*-function as values and the images with the resulting filenames are loaded. The filenames must include the full path to the files. The parameters `VOXELSIZEX`, `VOXELSIZEY` and `VOXELSIZEZ` are the physical dimension of the voxels of the images in meter. You don't have to change `VOXELSIZEZ` when you use a `JUMP` value >1.

If `DRIFTCORRECTION` is set "1", the global drift is extracted, by finding the shift vector which produces the best overlap of both full stacks. For that it first test the shift vectors on a three-dimensional raster ranging from -`DRIFT_RANGE` to `DRIFT_RANGE` in steps of `DRIFT_STEP` in all dimensions. It then starts with the optimal shift vector and further refines it using the [downhill-simplex method](http://en.wikipedia.org/wiki/Downhill_simplex).

If `ALLIGNSTACKS` is set to "1" the program goes on to allign the two stacks, in order to reduce artefacts due to time dependend stage drift during the measurement. The program replaces every image of the relaxed stack by a sum of images of the relaxed stack which best reproduces the corresponding image of the alive stack. So for every image of the relaxed stack it computes the cross-correlation with the corresponding voxel-shifted images of the alive stack.

```
S(z,dx,dy,dz)=crosscorrelation(...
    stack2(:,:,z),...
    circshift(stack1(:,:,z+dz),[dx dy]));
```

The shift with the maximal crosscorrelation value is found. Using a center of mass approach the optimum of the discretized function *S* is identified with subpixel accuracy. Then the correspondingly shifted image is calculated by weighted interpolation of the shifted images. If `SAVEALLIGNEDSTACK` is set to "1", the alligned image stack is saved in to the `DATAOUT` folder. Afterwards the gloabel drift correction is rerun to update the saved drift value.

# Table of Parameters

| name | [type](./ConfigFile) | default | explanation |
| ---- | ---- | ------- | ----------- |
| STACKA | string | *empty* | Directory and filename of the alive stack as format string for the *sprintf*-function of C++ |
| STACKR | string | *empty* | Directory and filename of the relaxed stack as format string for the *sprintf*-function of C++ |
| ZFROM | integer | *empty* | All integers ranging from `ZFROM` to `ZTO` in steps of `JUMP` are put into the *sprintf*-function as values and the images with the resulting filenames are loaded. |
| ZTO | integer | *empty* | *see ZFROM* |
| JUMP | integer | 1 | *see ZFROM* |
| VOXELSIZEX | float | 1.0 | Physical voxel dimension in X-direction. |
| VOXELSIZEY | float | 1.0 | Physical voxel dimension in Y-direction. |
| VOXELSIZEZ | float | 1.0 | Physical voxel dimension in Z-direction. |
| DRIFTCORRECTION | bool | 1 | If set to "1" the loaded stacks will be corrected for drift. |
| DRIFT_STEP | float | 2.0 | The step size with which the program rasters possible drift values as possible candidates for further refinement|
| DRIFT_RANGE | float | 30.0 | Range over which possible drift values are tested |
| ALLIGNSTACKS | bool | 1 | If set to "1" the two stacks are alligned along the Z-direction in order to reduce artefacts due to time dependend stage drift during the measurement |
| SAVEALLIGNEDSTACK | bool | 0 | If set to "1" the aligned stack is save intot hte `DATAOUT` directory |
| DATAOUT | string | *empty* | *see SAVEALLIGNEDSTACK* |
