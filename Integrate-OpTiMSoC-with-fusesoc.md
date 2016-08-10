# Project Description
The goal of this project is to 

1. make OpTiMSoC components available as fusesoc cores
2. simulate and synthesize OpTiMSoC systems with fusesoc

# Current State
## DONE
* compute_tile system synthesizes and works basically on nexys 4 ddr
* compute_tile system works in verilator

## TODO
* make examples part of the build again (requires fusesoc sim to build without running the simulation)
* update documentation

# New instructions

```shell
# get optimsoc
cd ~/src
git clone git@github.com:optimsoc/sources.git optimsoc
cd optimsoc
git checkout fusesoc

# build optimsoc
cd ~/src/optimsoc
make BUILD_EXAMPLES=no

# load optimsoc environment (ensure that no other glip/optimsoc parts are in the environment!)
. ~/src/optimsoc/objdir/dist/optimsoc-environment.sh

# build and run simulation
mdkir ~/src/sim_test_dir
cd ~/src/sim_test_dir
```

## Verilator simulation
```shell
# (at LIS: load verilator)
module load veripool/verilator/3.88

optimsoc-fusesoc --verbose --cores-root $HOME/src/optimsoc/examples sim optimsoc:examples:compute_tile_simonly
```

## Synthesis
```shell
# (at LIS: load vivado)
module load xilinx/vivado/2016.2

# synthesize
optimsoc-fusesoc --verbose --cores-root $HOME/src/optimsoc/examples build optimsoc:examples:compute_tile_nexys4ddr

# program device
optimsoc-fusesoc --verbose --cores-root $HOME/src/optimsoc/examples pgm optimsoc:examples:compute_tile_nexys4ddr

# debug connection
opensocdebugd uart speed=115200 device=/dev/ttyUSB1
```

## Behavioral simulation of Nexys4 DDR board system
```shell
optimsoc-fusesoc --verbose --cores-root $HOME/src/optimsoc/examples sim optimsoc:examples:compute_tile_nexys4ddr
```

After running the simulation, the simulated UART pseudo-terminal is printed (in the form of /dev/pts/NN). Use this terminal to connect using opensocdebugd.
```shell
# replace 9 with the terminal shown in the simulation run
opensocdebugd uart device=/dev/pts/9
```

It takes multiple minutes for the DRAM model to be initialized, so take your time...

### Vivado GUI
```shell
# from the dir where you ran fusesoc before
cd build/optimsoc_system_compute_tile_dm-nexys4ddr/sim-xsim/
vivado optimsoc_system_compute_tile_dm-nexys4ddr.xpr
```

* Ensure that simulation files are not removed when starting simulation: Project Settings -> Simulation -> **Uncheck** Clean up simulation files
* Click "Run Simulation"
* Add signals as required
* Press F3 (Run all)

