# Project Description
The goal of this project is to 

1. make OpTiMSoC components available as fusesoc cores
2. simulate and synthesize OpTiMSoC systems with fusesoc

# Dependencies
## fusesoc

* (IN PROGRESS) fusesoc Vivado backend for synthesis: https://github.com/olofk/fusesoc/pull/93
* (IN PROGRESS) core naming concept in fusesoc. Currently in discussion.
* (IN PROGRESS) conditional include of sources depending on build enviornment: https://github.com/olofk/fusesoc/issues/103

## OpTiMSoC


# Code
- OpTiMSoC working branch for this conversion is `fusesoc`
- We have a fusesoc fork at https://github.com/wallento/fusesoc
- Additional cores to support boards are at https://github.com/wallento/fusesoc_cores/


# Project Plan
## Milestone 1: Simulation of `compute_tile` with Verilator (early prototype) [DONE]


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
optimsoc-fusesoc --verbose --cores-root $HOME/src/optimsoc/sim sim optimsoc:sim:compute_tile
```

Open questions:

* how do we best pass parameters to verilator (e.g. our mem init file)


## Milestone 2: Full simulation (including MIG/DRAM Model) of `compute_tile` with Vivado for nexys 4 DDR (early prototype)

Requirements: 
* Vivado 2016.2 (`module load xilinx/vivado/2016.2`)

```shell
# setup as in Milestone 1, then

mkdir ~/src/sim2_test_dir
cd ~/src/sim2_test_dir
optimsoc-fusesoc --cores-root $HOME/optimsoc/syn sim optimsoc:system:compute_tile_dm-nexys4ddr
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


## Milestone 3: Synthesis of Milestone 2
Synthesis of Milestone 2 simulation

Same setup as in Milestone 2
~~~
mkdir ~/src/syn_test_dir
cd ~/src/syn_test_dir
optimsoc-fusesoc --cores-root $HOME/src/optimsoc/syn build optimsoc:system:compute_tile_dm-nexys4ddr
~~~