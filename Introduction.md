SAENO's main goal is to provide an easy way to perform unconstrained 3-D force reconstruction in semi-affine materials. As input the algorithm either takes stacks of confocal reflection data from which it measures the local displacements on its own, or can also take a allready measured displacement fields as input. Beside the [mode](./modes.md) that i just described (which is called "regularization") SAENO can also solve boundary value problems imposed to semiaffine materials in "relaxation" mode.

SAENO is run from the command line in the following way:

`SAENO CONFIG somedir/config.txt PARAM1 value1 PARAM2 value2 ...`

For all parameters of The programm it first loads the default values, which are defined in the source code. Next it opens the config-file stated in the command prompt and overwrites the parameters speficied in the config-file. After that it reads the parameter-value pairs that were further set in the command prompt and again ovewrites the previously set values. Taken together there are three sources of values for the parameters. The default values, the config-file and the command prompt. The command prompt has the highest priority, followed by the config-file. Parameters that are not set in one of them are set to the default value.
