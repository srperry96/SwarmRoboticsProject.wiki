This is the repo for the code written as a part of my BEng Electronic Engineering final year project 'Fault Detection in Robot Swarms'.


The simulator runs on linux, initialised via command line.
To run:
- Download/Clone Repo
- In terminal run the following commands
- ./bootstrap.sh
- ./configure
- make

Once compiled, use the following command line:
./bioinstsim2 -a sizex=50,sizey=50,resx=10,resy=10,help -e name=TEST,swarmbehav=AGGREGATION,errorbehav=STOP,misbehavestep=0,numabnormalagents=1,help -T maxspeed=0.1,count=20,fvsenserange=10,featuredepth=8,featuresenserange=6,bitflipprob=0.0, -M help -s 100,help -n 15000

This is an example simulation. Various parameters can be edited to change what is being simulated.

-'swarmbehav' is the behaviour of the swarm - can be AGGREGATION, DISPERSION, FLOCKING, HOMING.

-'errorbehav' is the faulty robot behaviour - can be RNDWK, CIRCL, STRLN, STOP. Being random movement, move in a circle, move in a straight line, and stop moving respectively.

-'misbehavestep' is the time step at which the faulty robot will start performing its faulty behaviour

-'count' is the number of robots in the swarm

-'featuredepth' is the number of values a feature in the feature vector can be

-The value after '-s' (100 in the example above) is the random seed used to initialise the simulation

-The value after '-n' (15000 in the example above) is the number of time steps to run the simulation for