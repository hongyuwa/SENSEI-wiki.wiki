# Input Files
## Namelists
### sensei.nml
The main namelist for SENSEI.
A description of its options can be found here: [[sensei.nml]]
### other namelists
Some other capabilities of the code are controlled by other namelists.

The turbulence models are controlled by [[sensei_turb.nml]].
This namelist will only be read if `flow_eqn = 'rans'`.

TODO: add description of other namelists


## Boundary Conditions
The boundary conditions are found in `<testcase>.bc`
A description of this file can be found here: [[sensei.bc]]

## MMS Input file
The mms inputs are found in a file `<mms_config_file>`, typically `mms.config`.
A description of this file can be found here: [[mms.config]]

# Output Files
## Restart File
## Data Output Files