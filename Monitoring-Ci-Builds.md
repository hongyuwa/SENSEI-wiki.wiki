## Monitoring CI Build

SENSEI uses Jenkins ( a fork of Hudson ) as its Continuous Integration Server.
To view the current status of SENSEI, open a web browser and go to:

columbia.aoe.vt.edu:8080

NB: You must ask Steve for access to Columbia, and it will only be from within the CFD Lab!

Currently, Jenkins clones SENSEI and does a complete clean build from scratch.
It then builds the documentation and places a time stamped copy of the reference manual into
roycfd.
As long as these tasks complete succesfully, it runs the unit tests.

In the future, further tests will be added, such as order of accuracy tests and regression tests.