SAENO incorporates Semi-affine elastic network theory as numerical tool for a variety of use cases. It is specialized on predicting the mechanical responds of collagen gels to cellular forces. For that matter it also incorporates a fiber pattern matching algorithm which extracts displacement fields from two image stacks of flouresence or reflection data of collagen gels. This Documentation describes how to access the full functionality of SAENO, by setting its parameters.

SAENO is run from the command line in the following way:

`SAENO CONFIG somedir/config.txt PARAM1 value1 PARAM2 value2 ...`

The programm first loads the default values for all parameters. Next it opens the config-file stated in the command prompt and overwrites the default values for the the parameters speficied in the config-file. After that it reads the parameter-value pairs that were further set in the command prompt and again ovewrites the previously set values. Taken together there are three sources of values for the parameters. The default values, the config-file and the command prompt. The command prompt has the highest priority, followed by the config-file. Parameters that are not set in one of them are set to the default value.

The follwing flowchart describes the algorithm from start ot end. This documentation is structured according to the process modules. Each module has its parameters, which are descibred in the respective chapter.
